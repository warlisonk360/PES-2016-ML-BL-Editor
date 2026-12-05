# Mod menu injetado (PC) — Etapas 1 e 2

Menu desenhado **por cima do jogo** (ImGui via Direct3D 9), aberto com
**Insert**. Roda dentro do `PES2016.exe` como um **proxy `d3d9.dll`**.

> Estado atual: **Etapa 2** — além de provar a injeção, o menu lê e grava na
> memória do próprio jogo (cura de lesão, dinheiro da Liga Master e placar da
> partida), sempre com ação explícita e opção de reverter. Na Master League
> ficam as opções do elenco e o dinheiro do clube; no Vida Futebolística fica o
> seu jogador. O guia **Comunicações** tira a espera da mensagem "Estabelecendo
> comunicações" da abertura (ajuste no `settings.dat`, com reverter). O guia
> **Placar** altera o resultado de uma partida em andamento (Amistoso etc.). Os
> saves de carreira não são tocados.

## Como funciona

```
PES2016.exe
   └─ importa d3d9.dll  →  <jogo>/d3d9.dll   (este proxy)
                              └─ LoadLibrary("d3d9_real.dll")  (DXVK renomeado)
                              └─ hook em Direct3DCreate9
                                   └─ hook em IDirect3D9::CreateDevice
                                        └─ hook em IDirect3DDevice9::EndScene
                                             └─ desenha o ImGui
```

- O jogo é **32-bit** (`PE32 i386`) e usa **DXVK** (D3D9 sobre Vulkan).
- O proxy repassa `Direct3DCreate9` e os quatro `D3DPERF_*` que o jogo importa.
- Os hooks são instalados **no lugar** (patch do slot com `VirtualProtect`), sem
  trocar o ponteiro da vtable — trocar o ponteiro quebra o DXVK.
- O menu é desenhado **antes** da `EndScene` original.
- `Insert` abre/fecha; `Esc` fecha; **setas/Tab + Enter** navegam no menu (o
  jogo prende o cursor no X11, então mouse absoluto não funciona).
- `modmenu.log` (ao lado da DLL) registra o que aconteceu.

## O que o menu faz

No topo do menu há um seletor com quatro guias — **Master League**,
**Vida Futebolística** (Rumo ao Estrelato), **Comunicações** e **Placar**. Cada
modo de carreira mostra apenas as opções daquele tipo e guarda seu próprio
resultado de busca (a busca feita na ML não aparece na aba BL, e vice-versa).

| Modo | Seção | Ação |
|---|---|---|
| **Master League** | **Jogador do elenco** | digite o nome (aceita minúsculas), **Procurar jogador** (ou Enter no campo) localiza o registro na memória e mostra as cópias, o ID e a lesão atual |
| | | **Curar lesão** grava `0`; **Lesionar (teste)** grava `44`; **Reverter lesão** volta ao valor lido |
| | **Dinheiro da Liga Master** | digite o saldo que aparece em **Negociação → Fundos do time** e aperte Enter (ou **Procurar saldo**); depois digite o novo saldo e aperte Enter (ou **Aplicar**); **Reverter** devolve o valor original |
| **Vida Futebolística** | **Seu jogador** | as mesmas opções de lesão, aplicadas ao registro do seu jogador no BL |
| **Comunicações** | **Abertura mais rápida** | **Encurtar a mensagem "Estabelecendo comunicações"** desmarca a porta UDP automática e zera a porta no `settings.dat`; **Voltar à espera normal** reverte para automático/5739 |

O BL não tem dinheiro de clube, então essa seção não aparece nesse modo.

### Placar da partida

A aba **Placar** altera o resultado de um **Amistoso/partida em andamento**
(não mexe em save). Ela mostra o time da casa e o placar lido da memória; os
campos **Casa** e **Fora** aceitam o novo resultado e **Enter** (ou **Aplicar
placar**) grava. **Reverter** volta ao placar de antes do primeiro Aplicar.

O placar real é a **soma de 8 contadores** em `team+0x1E8` (o dword em `+0x1F8`
não entra). O endereço do time muda a cada partida, então um **inline hook** em
`0x1b63528` (o mesmo ponto que o trainer do FLiNG patcheia) captura o ponteiro
do time da casa em tempo real; o time de fora fica em `home+0x24CB0`.

O HUD só redesenha o número com a partida **rodando**. Se o menu for aberto num
reinício/intervalo, o novo placar aparece assim que o jogo volta a correr. Para
não apagar um gol natural, o **Reverter** só restaura se a fonte ainda estiver
exatamente no valor aplicado; se a fonte mudou, ele recusa e avisa na tela.

### Comunicações: por que a abertura demora

O `Settings.exe` grava o `settings.dat` como um **dump cru de 360 bytes** do
struct `SettingsData` (magic `WECF`, versão `0x67`). O campo *UDP Port* fica em
`0x24` e a opção *Automático* é o **bit 5** do `int32` em `0x08`. Com o
automático ligado o jogo usa a porta padrão **5739** e, na abertura, faz um
teste de conexão UDP que segura a mensagem "Estabelecendo comunicações" por
10–15 s.

Desmarcar *Automático* e pôr porta `0` (o que o menu faz) dispensa esse teste:
o jogo nem chega a abrir o socket e vai direto ao menu. A mensagem pode ainda
aparecer por poucos segundos durante o carregamento, mas **não segura mais a
abertura**. O ajuste é aplicado no carregamento da DLL, **antes** de o jogo ler
o arquivo — por isso o aviso de fechar e abrir o jogo. A opção fica gravada em
`modmenu_sem_comunicacoes.txt`;
um marcador `modmenu_sem_comunicacoes.aplicado` garante que o **reverter** só
desfaça o que o mod alterou, sem mexer numa configuração ajustada à mão.

A busca usa a mesma lógica do
[treinador externo](../treinador-pc/treinador.py): procura o nome no registro de
228 bytes (`0xE4`), valida altura/peso e agrupa pelo ID mais comum. A varredura
leva ~1 s e bloqueia o frame só nesse instante.

O dinheiro da ML fica na memória como `int32` = saldo exibido ÷ 100
(`$27.486.800` → `274868`). Como esse valor também aparece por coincidência em
buffers de áudio e de pilha, a busca:

1. ignora regiões de DLL/EXE (`MEM_IMAGE`), o próprio módulo e endereços
   desalinhados;
2. relê os candidatos ~0,5 s depois e **descarta os que já mudaram** — só sobra o
   campo estável da carreira;
3. antes de gravar, confere se o valor ainda é o mesmo da busca; se mudou (outra
   tela, carregamento), **não grava** e registra no log.

## Próximas alterações (anotado)

Pendências pedidas para o modo **Vida Futebolística (Rumo ao Estrelato)**, todas
aplicadas **somente ao meu jogador** (os outros jogadores continuam normais):

1. **Stamina infinita** — a energia/fadiga do meu jogador não cai durante a
   partida.
2. **Imunidade a lesão** — o meu jogador nunca se lesiona. É diferente do campo
   `lesao` do registro de 228 bytes já usado pela busca: aquele é o estado salvo;
   aqui é impedir a lesão de acontecer em partida.

Ainda falta localizar, na memória, o campo de stamina/fadiga em partida e o ponto
que decide a lesão do jogador controlado. Quando localizados, a ideia é expor
cada um como um botão com **Aplicar/Reverter**, no mesmo padrão das outras
seções (ação explícita, valor original guardado e checagem antes de reverter).

## Compilar

Requisitos (sem sudo): Zig 0.13+ e o fonte do ImGui.

```bash
# uma vez
mkdir -p /tmp/opencode/toolchain
curl -L -o /tmp/opencode/toolchain/zig.tar.xz \
  https://ziglang.org/download/0.13.0/zig-linux-x86_64-0.13.0.tar.xz
tar -xf /tmp/opencode/toolchain/zig.tar.xz -C /tmp/opencode/toolchain
mv /tmp/opencode/toolchain/zig-linux-x86_64-0.13.0 /tmp/opencode/toolchain/zig

git clone --depth 1 https://github.com/ocornut/imgui.git /tmp/opencode/vendor/imgui

# compilar
cd mod-menu-pc
./build.sh
```

Saída: `build/d3d9.dll` (~1,2 MB).

## Instalar

1. Feche o jogo e o Bottles.
2. Rode `./install.sh` (copia `d3d9.dll` + `d3d9_real.dll` para a pasta do jogo).
3. Na garrafa **Games**, em **DLL Overrides**, adicione `d3d9` = `n,b`
   (nativo primeiro). Sem isso o Wine carrega a d3d9 embutida e ignora o proxy.
4. Abra o jogo. Ao entrar em qualquer parte 3D, aperte **Insert**.

O `install.sh` usa por padrão a garrafa `Games` do Bottles Flatpak. Para outro
caminho:

```bash
GAME_DIR="/caminho/Pro Evolution Soccer 2016" ./install.sh
```

## Desinstalar

```bash
./uninstall.sh
```

Remove `d3d9.dll`, `d3d9_real.dll` e `modmenu.log` da pasta do jogo. O override
`d3d9=n,b` pode ficar (não atrapalha).

## Diagnóstico

`modmenu.log`, na pasta do jogo, deve conter algo como:

```
=== d3d9 proxy (mod menu) anexado ao jogo (safe_mode=0) ===
Direct3DCreate9(32) chamado
LoadLibrary(C:\Games\...\d3d9_real.dll) = 78A30000
Direct3DCreate9 -> 02DD3DC8
vtable ptr = 790CE000
vtable do IDirect3D9 patchada in-place (CreateDevice idx 16 ok, CreateDeviceEx idx 20 ok)
hook_CreateDevice entrou (orig=78A32980 this=02E92760)
CreateDevice hr=0x00000000 hwnd=0005006C dev=042A6440
EndScene hookado in-place (idx 42, orig=78A53DA0)
WndProc subclassado (antigo=78AA33C0 novo=79ED1910)
ImGui inicializado (hwnd=0005006C dev=042A6440)
menu ABERTO (Insert)
teclado: DirectInput8Create interceptado
teclado: DirectInput interceptado
teclado: GetDeviceState interceptado (vtable=7A59F540)
[ML] busca de 'WARLISON': 18 ocorrencias
[ML] registros validos: 2 (1.5 s)
[ML] jogador escolhido: ID=00100000 copias=2 lesao=0
[ML] lesao copia 0: 0 -> 44 (0xf9533a9a)
[ML] lesao copia 1: 0 -> 44 (0xfc5018ca)
[ML] lesao copia 0 revertida para 0 (0xf9533a9a)
[ML] lesao copia 1 revertida para 0 (0xfc5018ca)
dinheiro: alvo=274868 achados=2 (0.7 s)
dinheiro 0x0af1f92c: descartado (valor instavel)
dinheiro: 1 candidato(s) estavel(is) de 2
dinheiro 0xfcf3c0b8: 274868 -> 999999
dinheiro 0xfcf3c0b8 revertido para 274868
```

Modo de segurança: crie um arquivo vazio `modmenu_nohook.txt` na pasta do jogo
para o proxy carregar mas **não** instalar nenhum hook. Serve para confirmar que
o problema é o hook e não o proxy:

```
=== d3d9 proxy (mod menu) anexado ao jogo (safe_mode=1) ===
MODO SEGURO: hooks de Direct3D e entrada nao instalados
Direct3DCreate9(32) chamado
MODO SEGURO: vtable nao foi hookada
```

Se o jogo não abrir ou a tela ficar preta, rode `./uninstall.sh` — o jogo volta
ao normal na próxima execução.

## Notas técnicas

- **Exports sem `@N`**: o linker do Zig decora funções `__stdcall`
  (`Direct3DCreate9@4`), mas o jogo importa o nome puro. O
  [`tools/fix_exports.py`](tools/fix_exports.py) reescreve a tabela de nomes do
  PE em ordem alfabética após o link (o loader faz busca binária).
- **Índices de vtable**: `IDirect3D9::CreateDevice` = 16 e
  `IDirect3D9Ex::CreateDeviceEx` = 20; `IDirect3DDevice9::EndScene` = 42.
- **Hook in-place, não cópia da vtable**: o DXVK devolve objetos cujo
  funcionamento depende da vtable original. Substituir o ponteiro da vtable
  (mesmo com todos os 22/134 slots copiados) fazia o jogo saltar para memória
  inválida. A solução é proteger a página com `VirtualProtect` e trocar só o
  slot desejado, preservando o ponteiro da vtable e o tamanho real dela.
- **`ImGui::Render()`**: no backend DX9 é preciso chamar `ImGui::Render()`
  (e não `ImGui::EndFrame()`) antes de `ImGui_ImplDX9_RenderDrawData`, senão os
  dados de desenho não são montados.
- **Mouse**: o jogo mantém o ponteiro preso/centralizado no X11 (grab), então
  a posição absoluta do cursor não chega ao ImGui. O menu usa navegação por
  teclado (`NavEnableKeyboard`): setas, Enter e Esc.
- **Teclado modal**: o menu recebe as teclas pela subclasse da janela
  (`ImGui_ImplWin32_WndProcHandler`). O jogo não lê o teclado por mensagens: ele
  usa o **DirectInput8**, então com o menu aberto o proxy intercepta a criação
  dos dispositivos e **zera o estado do teclado** em `IDirectInputDevice8::
  GetDeviceState` (256 bytes); `WM_INPUT` também é consumido. Assim as teclas
  navegam o menu e **não chegam ao jogo**. Sem o menu, o estado passa direto.
- **Campos numéricos**: `InputInt` vira três itens de foco (campo + `+`/`-`),
  o que atrapalha a navegação por teclado; por isso o saldo usa `InputText` com
  filtro decimal, e **Enter no campo** já dispara buscar/aplicar. O campo do
  nome também busca com Enter e converte o texto para maiúsculas (os registros
  do jogo são em maiúsculas).
- **`Direct3DCreate9` é chamado 3 vezes** pelo jogo; o patch do slot é
  idempotente (se o slot já aponta para o hook, nada é feito).
- **`settings.dat`**: o menu não reimplementa o formato — ele só lê os 360
  bytes, confere o magic `WECF` e altera flags (`0x08`) e porta (`0x24`). Se o
  arquivo estiver inválido ou ausente, o botão não faz nada e o log registra.
  Como o jogo reescreve o arquivo ao fechar, o ajuste é feito no `DllMain`, e
  não no clique. Valores padrão confirmados em `SettingsData::InitDefault`:
  flags `0x30` (automático ligado) e porta `5739`.
- **Sem hooks de rede**: a abertura é resolvida só pelo `settings.dat`. Medições
  com a opção ligada mostraram **zero** chamadas de `socket`/`bind`/`send`/
  `recv` no boot e o menu principal em ~25 s (antes 45–63 s). A mensagem ainda
  pisca por poucos segundos durante o carregamento, mas não segura mais a
  abertura.
- **Segurança**: nenhuma gravação acontece sem apertar um botão. Toda escrita é
  registrada no log com o valor antigo. Antes de alterar a lesão, o menu
  revalida nome, ID, altura e peso do registro; antes de reverter, também
  confirma que o valor continua sendo o último aplicado pelo menu. O dinheiro
  segue a mesma validação e pode receber várias aplicações antes de reverter
  ao valor original. O save em disco não é alterado diretamente; se o jogo for
  encerrado sem salvar, nada muda.

## Teste automático da busca

Crie um arquivo vazio `modmenu_autoscan.txt` na pasta do jogo: ao abrir o menu,
ele procura o nome que estiver no campo **Jogador** e registra o resultado no
`modmenu.log` (útil para conferir se a memória da carreira já carregou):

```
menu ABERTO (Insert)
autoscan: procurando 'WARLISON'
[ML] busca de 'WARLISON': 17 ocorrencias
[ML] registros validos: 2 (1.0 s)
[ML] jogador escolhido: ID=00100000 copias=2 lesao=0
```
