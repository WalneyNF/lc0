# WMK LC0 — Motor de Xadrez com Rede Neural

[![Projeto LCZero](https://img.shields.io/badge/LCZero-Leela%20Chess%20Zero-6b55c9)](https://lczero.org/)
[![Protocolo](https://img.shields.io/badge/Protocolo-UCI-287a52)](https://www.shredderchess.com/chess-info/features/uci-universal-chess-interface.html)
[![Plataforma](https://img.shields.io/badge/Plataforma-Windows%20%7C%20Linux%20%7C%20macOS-3976a8)](#compila%C3%A7%C3%A3o)

> Fork de desenvolvimento do **Leela Chess Zero (LC0)** mantido por Walney Moreira Klein. O objetivo é estudar, compilar, testar e integrar o motor LC0 ao ecossistema WMK Chess.
>
> **Este repositório é exclusivamente o projeto do MOTOR.** O treinamento e a preparação de redes Maia são mantidos em outro fork: [WalneyNF/maia-chess](https://github.com/WalneyNF/maia-chess).

---

## 1. Dois projetos separados, com responsabilidades diferentes

O ecossistema de xadrez WMK mantém dois repositórios independentes. Eles se complementam, mas não são o mesmo programa e não devem ser confundidos.

| Repositório | Responsabilidade | Resultado principal |
|---|---|---|
| **[WalneyNF/lc0](https://github.com/WalneyNF/lc0)** — este repositório | Código C++ do motor, backends de inferência, busca, protocolo UCI e compilação do executável. | `lc0.exe` / `lc0` |
| **[WalneyNF/maia-chess](https://github.com/WalneyNF/maia-chess)** | Preparação de partidas, datasets, experimentos e treinamento das redes Maia. | Pesos/modelos de rede, conforme o pipeline e o formato suportado. |

### Como os dois projetos trabalham juntos

```text
             REPOSITÓRIO DE TREINAMENTO
             WalneyNF/maia-chess
                       |
          PGNs -> preparação dos dados
                       |
              treinamento da rede
                       |
                pesos da rede
                       |
                       v
                 REDE COMPATÍVEL
                  com o LC0
                       |
                       v
              REPOSITÓRIO DO MOTOR
                 WalneyNF/lc0
                       |
             lc0.exe + arquivo de pesos
                       |
                       v
              Interface UCI de xadrez
             Arena 3.5 / WMK Chess Studio
```

O fork `maia-chess` não compila o executável LC0. O fork `lc0` não é o ambiente de treinamento Maia. O motor carrega pesos compatíveis em tempo de execução; gerar esses pesos é uma etapa separada, realizada no projeto de treinamento ou obtida de uma distribuição de modelos.

**Importante:** nem todo checkpoint produzido por um treinamento é automaticamente compatível com LC0. É necessário validar arquitetura, formato, versão e ferramentas de conversão/exportação exigidas pelo modelo.

---

## 2. O que é o LC0?

Leela Chess Zero (LC0) é um motor de xadrez que utiliza redes neurais para avaliar posições e orientar sua busca. Ele implementa o protocolo **UCI (Universal Chess Interface)**, permitindo sua utilização em interfaces gráficas e ferramentas de análise.

O LC0 é composto, em linhas gerais, por:

- **Motor e busca:** gerencia posições, árvore de busca e seleção de jogadas.
- **Rede neural:** fornece avaliação e política de jogadas.
- **Backend:** executa a inferência na CPU ou em hardware compatível.
- **Interface UCI:** permite comunicação com Arena, Nibbler e outras GUIs.
- **Arquivo de pesos:** contém os parâmetros da rede carregada pelo motor.

O executável e os pesos são componentes distintos. Compilar o motor não cria nem treina uma rede neural.

Projeto original: [LeelaChessZero/lc0](https://github.com/LeelaChessZero/lc0).

---

## 3. Objetivos deste fork WMK

Este fork é uma área independente para:

1. Manter uma versão compilável do motor LC0.
2. Investigar e corrigir o processo de build no Windows.
3. Produzir builds de CPU sem exigir CUDA.
4. Avaliar backends e alternativas de execução conforme o hardware disponível.
5. Testar redes Maia e outras redes compatíveis.
6. Validar o funcionamento por UCI em Arena 3.5 e no futuro WMK Chess Studio.
7. Documentar alterações em relação ao projeto original.

As modificações deste fork devem permanecer identificáveis e não devem ser confundidas com alterações feitas no repositório de treinamento Maia.

## 4. Compilação

O LC0 utiliza o sistema de build Meson/Ninja e requer um compilador C++ compatível com C++20, Python e as bibliotecas necessárias ao backend escolhido.

### 4.1. Windows — build de CPU

O objetivo inicial deste fork é oferecer uma compilação para Windows que funcione em **CPU**, sem exigir CUDA ou cuDNN.

A configuração de CPU pode utilizar uma biblioteca BLAS, como OpenBLAS. O desempenho depende do processador, da biblioteca instalada, da rede carregada e das opções de compilação.

Requisitos gerais:

- Windows 10/11 de 64 bits.
- Visual Studio 2019 16.11 ou superior, com ferramentas C++.
- Python 3.
- Meson.
- Ninja.
- Git.
- OpenBLAS ou outra implementação BLAS compatível, conforme a configuração.

Este fork mantém um workflow de GitHub Actions para automatizar a tentativa de build Windows/CPU. Consulte a aba **Actions** para acompanhar cada execução e verificar se o artefato foi produzido.

**Atenção:** um workflow iniciado ou concluído sem erro não significa, por si só, que o executável foi validado. Depois do build, ainda é necessário testar o binário, o backend, o carregamento dos pesos e o protocolo UCI.

### 4.2. Compilação local

O processo geral do projeto LC0 utiliza Meson e Ninja. A configuração exata depende do backend e das bibliotecas disponíveis.

Em ambientes nos quais o script de build do projeto esteja configurado:

```powershell
python -m pip install --upgrade meson ninja
```

Depois, configure e compile usando as opções correspondentes à versão e ao backend desejados. Consulte também:

- [Instruções de compilação para Windows](windows-build.md)
- [Documentação oficial do LC0](https://lczero.org/dev/)

Não copie comandos de CUDA para uma compilação CPU. CUDA, cuDNN, OpenBLAS, DNNL e ONNX Runtime são caminhos de backend distintos.

### 4.3. Outros backends

O código original do LC0 oferece suporte a diferentes caminhos de execução, conforme plataforma, dependências e versão:

| Backend | Uso |
|---|---|
| BLAS / OpenBLAS | Inferência em CPU. |
| DNNL / oneDNN | Inferência em CPU com biblioteca Intel oneDNN. |
| CUDA | GPUs NVIDIA compatíveis. |
| ONNX Runtime | Execução por provedores ONNX disponíveis na plataforma. |
| HIP / ROCm | GPUs AMD compatíveis, conforme suporte e configuração. |
| SYCL | Caminho experimental para hardware e toolchain compatíveis. |
| Metal | GPUs Apple, em plataformas suportadas. |

Nem todos os backends estão disponíveis em todas as plataformas ou workflows deste fork. A presença de suporte no código upstream não significa que exista um binário WMK já compilado para ele.

---

## 5. Executar o motor

Depois de compilar, o executável normalmente será `lc0.exe` no Windows. Para iniciar com uma rede compatível:

```powershell
.\lc0.exe --weights="C:\caminho\para\rede.pb.gz"
```

O caminho do arquivo de pesos deve apontar para uma rede suportada pela versão do motor.

Também é possível configurar o caminho dos pesos na interface gráfica que inicia a engine. Não é necessário colocar o arquivo de pesos dentro do repositório de código-fonte.

### Teste básico do executável

```powershell
.\lc0.exe --help
```

O teste acima verifica se o programa inicia e apresenta as opções de linha de comando. Ele ainda não comprova que uma rede específica foi carregada corretamente.

### Teste do protocolo UCI

Envie os comandos abaixo ao processo do motor, um por vez:

```text
uci
isready
ucinewgame
position startpos
go nodes 1
```

Respostas esperadas incluem:

- `uciok` após a inicialização UCI;
- `readyok` após `isready`;
- `bestmove ...` após a busca.

O teste com um nó é útil para validar rapidamente a comunicação e, em contextos Maia específicos, pode ser relevante para observar a previsão de jogada sem uma busca profunda. Para análise convencional, use os limites de busca apropriados ao objetivo.

---

## 6. Utilização com redes Maia

As redes Maia são modelos treinados para representar padrões de jogada humana em diferentes níveis. O projeto de treinamento e preparação dos dados está em:

**[WalneyNF/maia-chess — Treinamento e preparação das redes](https://github.com/WalneyNF/maia-chess)**

O fluxo de utilização é:

1. Preparar e selecionar partidas no projeto de treinamento.
2. Gerar o dataset de treinamento e validação.
3. Treinar ou ajustar o modelo no ambiente Maia.
4. Exportar/converter o resultado para um formato efetivamente suportado pelo LC0, quando necessário.
5. Abrir o LC0 e apontar para o arquivo de pesos compatível.
6. Testar a rede em uma GUI UCI e comparar os resultados.

A rede Maia não é compilada dentro do executável. O LC0 é o mecanismo de execução; os pesos são carregados separadamente.

O nome ou rating de um modelo, como Maia 1100, identifica seu alvo/treinamento, não garante um Elo idêntico em toda GUI, controle de tempo ou conjunto de partidas.

---

## 7. Integração com Arena 3.5 e WMK Chess Studio

O LC0 deve funcionar como uma engine externa por meio do protocolo UCI.

Na GUI:

1. Cadastre o executável `lc0.exe`.
2. Selecione o diretório de trabalho, quando necessário.
3. Configure os parâmetros de inicialização, incluindo o caminho dos pesos.
4. Inicie a engine e verifique se a GUI recebe a identificação UCI.
5. Faça uma partida de teste e confirme que a engine retorna jogadas.

O objetivo de integração é permitir que o WMK Chess Studio gerencie o LC0 como um motor UCI, sem incorporar o código do treinamento Maia ao processo do motor.

---

## 8. Estrutura conceitual do ecossistema

| Componente | Responsabilidade |
|---|---|
| Maia Chess Database & Training Studio | Biblioteca PGN, SQLite, pesquisa, filtros e seleção de partidas. |
| WalneyNF/maia-chess | Pipeline Maia, preparação de dados e experimentos de treinamento. |
| WalneyNF/lc0 | Código-fonte, compilação e execução do motor neural. |
| WMK Chess Studio | Interface de gerenciamento de engines, partidas, análise e integração UCI. |
| Arena 3.5 | Ambiente externo de referência para testes de compatibilidade UCI. |

Esses componentes podem trocar arquivos e configurações, mas permanecem projetos separados. Cada repositório deve manter seu próprio histórico, dependências, documentação e processo de build.

---

## 9. Diagnóstico de problemas

Ao relatar falhas de compilação ou execução, inclua:

- Sistema operacional e arquitetura.
- Commit/branch utilizado.
- Backend selecionado.
- Versões de Visual Studio, Python, Meson e Ninja.
- Log completo da etapa que falhou.
- Comando de build executado.
- Se o erro ocorreu na configuração Meson, compilação Ninja, linkedição ou inicialização do motor.

Para problemas no carregamento da rede, informe também o formato e a origem do arquivo de pesos, além da mensagem de erro completa.

Não remova diretórios de build ou dependências antes de guardar os logs da falha. Isso facilita reproduzir e corrigir o problema.

## 10. Referências

- [Fork WMK — lc0](https://github.com/WalneyNF/lc0)
- [Fork WMK — maia-chess](https://github.com/WalneyNF/maia-chess)
- [Projeto original LCZero](https://github.com/LeelaChessZero/lc0)
- [Site oficial LCZero](https://lczero.org/)
- [Documentação de desenvolvimento LCZero](https://lczero.org/dev/)
- [GitHub Actions](https://docs.github.com/pt/actions)

## 11. Licença

O projeto LC0 é distribuído sob a **GNU General Public License versão 3 ou, a critério do usuário, qualquer versão posterior (GPL-3.0-or-later)**, com permissões adicionais descritas nos arquivos de origem aplicáveis.

Este fork deriva do projeto Leela Chess Zero. Preserve os avisos de copyright e licença dos arquivos originais e consulte o arquivo `LICENSE` antes de redistribuir modificações ou binários. Bibliotecas e backends de terceiros podem possuir licenças próprias.

---

**WMK — Walney Moreira Klein**

Este repositório cuida do motor. O treinamento das redes permanece no fork separado `WalneyNF/maia-chess`.
