# DEP ARR List

Partidas e chegadas no radar de solo.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest) · [Manual em PDF](manual/DEP-ARR-List-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=downloads)

![DEP ARR List](images/dep-arr-list.png)

## Instalar e usar, em resumo

1. Descarrega [`DEP-ARR-List-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRARR` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **DEP / ARR List** mostra as próximas partidas com a hora de descolagem e as próximas chegadas.

### Para que serve

- Ver a ordem das partidas.
- Saber quem chega na próxima hora.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`DEP-ARR-List-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`DEP-ARR-List-Setup.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`DEP-ARR-List.zip`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`DEP-ARR-List.dll`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **DEP-ARR-List-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **DEP ARR List** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **DEP-ARR-List-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **DEP-ARR-List-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **DEP-ARR-List.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim a lista de chegadas do Ground Radar fica fechada ao abrir.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `GRpluginSettingsLocal.txt` (pasta do Ground Radar) | No fim, para cada aeroporto | `[LPFR]` `List_Arrival=0` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **DEP-ARR-List.dll**.
3. Clica em **DEP ARR List** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **DEP-ARR-List-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **DEP-ARR-List-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **DEP ARR List**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

## A janela

### A DEP / ARR List

![A DEP / ARR List](images/dep-arr-list-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a lista de sítio. |
| **2** | Partidas. **TTOT** é a hora prevista de descolagem. |
| **3** | Chegadas dos próximos 60 minutos. |
| **4** | **TOTAL** de voos. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRARR` e carrega em <kbd>Enter</kbd>. A lista aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

> [!NOTE]
> A TTOT é o slot (CTOT), se houver. Se não, é a hora do push mais 10 minutos; antes disso, a EOBT mais 10 minutos.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRARR` | Abre ou fecha a lista. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/DEP-ARR-List/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh DEP-ARR-List
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
