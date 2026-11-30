<img src="https://github.com/mega-gerson4/Free-Game-ROM/releases/download/v3.5/MEGA-Logo.png" alt="Logo vermelha — Trun Game Free Rom" width="110"> <img src="https://github.com/mega-gerson4/Free-Game-ROM/releases/download/v3.5/MEGA-2.png" alt="Logo azul — Trun Game Free Emu" width="110">

# Free Game ROM

**Versão atual: 3.5 — Trun Game Free Mega.**

**A versão 3.5 chegou com força e duas logos!** Agora são dois aplicativos: **Trun Game Free Rom**, com o chapéu vermelho, e **Trun Game Free Emu**, com o chapéu azul. Cada um tem seu catálogo, sua interface e seu histórico local.

O pacote reúne **91 entradas de catálogo**: **46 em Rom** e **45 em Emu**. Algumas entradas oferecem mais de um endereço para escolher. O download contém o código do aplicativo, instaladores, configurações, créditos e imagens; jogos, ROMs e emuladores prontos não estão incluídos.

**[BAIXAR ZIP — recomendado](https://github.com/mega-gerson4/Free-Game-ROM/releases/download/v3.5/01-Trun-Game-Free-Mega-3.5.zip)** · **[BAIXAR RAR](https://github.com/mega-gerson4/Free-Game-ROM/releases/download/v3.5/02-Trun-Game-Free-Mega-3.5.rar)**

[Instruções e detalhes da release 3.5](https://github.com/mega-gerson4/Free-Game-ROM/releases/tag/v3.5)

## O que chegou na versão 3.5

- **Rom — Red Edition:** catálogo com 46 entradas e logo vermelha.
- **Emu — Blue Edition:** catálogo com 45 entradas e logo azul.
- Seleção de até **três endereços por entrada**, com ações **COPIAR** e **ABRIR**.
- Busca por nome, categoria ou endereço, filtros e navegação por páginas.
- **DataSense:** histórico e preferência de idioma separados para Rom e Emu.
- **Flash Boot 1.4:** exibição do tempo de inicialização no Windows e Linux, conforme o carregamento real.
- Pasta **Recovery** para recuperar arquivos auxiliares ausentes e reparadores próprios de cada sistema.
- Tratamento do carregamento de ícones no Windows e ferramenta para atualizar uma pasta 3.5 existente.

## Download e instalação

1. Abra **Releases** e escolha a **versão 3.5**.
2. Em **Assets**, baixe **01-Trun-Game-Free-Mega-3.5.zip** ou **02-Trun-Game-Free-Mega-3.5.rar**. Basta escolher um dos dois.
3. Extraia **todos os arquivos** para uma pasta no computador.
4. Execute o instalador correspondente ao seu sistema, conforme a tabela abaixo.
5. Aguarde a mensagem de resultado.
6. Abra **Rom** ou **Emu** na pasta extraída.

| Sistema | Instalador | Como abrir depois |
| --- | --- | --- |
| Windows 10/11 | `Installer Windows.bat` | `Trun Game Free Rom.exe` ou `Trun Game Free Emu.exe`, gerados na pasta. |
| Linux com Tcl/Tk | `sh "Installer Linux.sh"` | Atalhos `.desktop` de Rom e Emu, ou os inicializadores `.sh` gerados na pasta. |
| macOS com ferramentas Swift | `Installer macOS.command` | `Trun Game Free Rom.app` ou `Trun Game Free Emu.app`, compilados na pasta. |

**No Windows, use Installer Windows.bat para instalar.** O arquivo `setup.exe` contém apenas uma **prévia BETA** com uma mensagem informativa; a instalação pública por ele ainda está indisponível.

O instalador Windows verifica o **.NET Framework 4.7.2 ou superior** e utiliza o compilador C# do Framework para gerar os dois executáveis. Caso o Framework necessário não seja encontrado, oferece abrir a página oficial da Microsoft; depois de instalar o requisito, execute o instalador novamente.

Na versão 3.5, os aplicativos e seus auxiliares permanecem na pasta do projeto. **Mantenha a pasta inteira**, incluindo `assets` e `data`, mesmo quando estiverem ocultas. No Windows, não são criados atalhos na área de trabalho. No Linux, também são criadas entradas no menu de aplicativos; se mover a pasta, execute novamente o instalador para atualizar esses caminhos.

O arquivo **SHA256SUMS.txt**, disponível na release, contém os hashes do ZIP e do RAR. Os dois pacotes preservam os mesmos **59 arquivos** recebidos, incluindo as duas logos em PNG e ICO.

## Arquivos ocultos, reparação e atualização

Após a instalação no Windows, os instaladores e as pastas auxiliares ficam ocultos. **Os dois executáveis principais permanecem visíveis.** Para encontrar os auxiliares novamente, ative **Itens ocultos** no Explorador de Arquivos.

No Linux, a lista `.hidden` é respeitada por gerenciadores de arquivos compatíveis. No macOS, o instalador oculta as pastas auxiliares e mantém os aplicativos visíveis.

| Sistema | Reparador |
| --- | --- |
| Windows | `Repair Windows Installer.bat` |
| Linux | `Repair Linux Installer.sh` |
| macOS | `Repair macOS Installer.command` |

Os reparadores recuperam arquivos ausentes de `assets` a partir de **Recovery/assets** e executam novamente a instalação. Os arquivos auxiliares que já existem são preservados. Se faltar o catálogo em `data`, extraia novamente o pacote completo.

**Para uma instalação 3.5 existente com problema de ícone no Windows:** feche Rom e Emu, execute **Update Existing Windows.bat** no pacote novo e selecione a pasta 3.5 antiga quando solicitado. A ferramenta faz backup dos arquivos substituídos e recompila os dois executáveis, preservando os catálogos, as imagens PNG e o DataSense. Esse atualizador exige uma pasta 3.5 já instalada.

## Como usar

- Abra **Rom** para consultar o catálogo de páginas de ROMs, ou **Emu** para consultar o catálogo de emuladores.
- Escolha uma categoria ou use a busca para localizar uma entrada.
- Use **ANTERIOR/PRÓXIMO** para navegar pelas páginas. No Windows e Linux, a roda do mouse também muda a página; no Windows, há suporte a **Page Up/Page Down**.
- Clique em **ABRIR** na entrada para ver os endereços disponíveis.
- Selecione um endereço e use **COPIAR** para enviá-lo à área de transferência, ou **ABRIR** para acessá-lo no navegador padrão.
- Consulte o **HISTÓRICO** do DataSense para ver os links copiados naquele aplicativo.
- Os idiomas principais são português, inglês e espanhol. Francês, alemão, japonês e chinês aparecem como opções **BETA** e podem usar textos em inglês.
- Ao instalar, consulte **Read More** se aparecer **BUILD SUCCESS** ou **BUILD FATAL ERROR**.

O conteúdo e a disponibilidade de cada página externa dependem do próprio site.

## Plataformas dos catálogos

| Categoria | Rom | Emu |
| --- | ---: | ---: |
| Nintendo | 14 | 14 |
| Sony / PlayStation | 6 | 6 |
| Microsoft / Xbox | 7 | 3 |
| Sega | 7 | 6 |
| Capcom | 2 | 0 |
| Commodore | 2 | 2 |
| Diretórios | 8 | 0 |
| Multissistema | 0 | 5 |
| Arcade | 0 | 1 |
| Computadores | 0 | 5 |
| Outros | 0 | 3 |
| **Total** | **46** | **45** |

Esses números representam **entradas de catálogo**. Há 48 endereços preenchidos em Rom e 75 em Emu, com possíveis repetições entre entradas. As plataformas são categorias; os jogos e emuladores possuem requisitos próprios.

## O que existe no pacote e no código

| Componente | Função |
| --- | --- |
| Windows: Batch, PowerShell e C# / Windows Forms | Verificação de dependências, compilação, instalação e interfaces dos dois aplicativos. |
| Linux: Shell e Tcl/Tk | Instalação, interfaces, inicializadores e atalhos `.desktop`. |
| macOS: Shell e SwiftUI | Compilação e organização dos dois aplicativos `.app`. |
| `data/roms.tsv` e `data/emulators.tsv` | Catálogos com nomes, categorias e até três endereços por entrada. |
| `assets` | As duas logos, configurações de tema e arquivos auxiliares necessários. |
| `Recovery/assets` | Cópia de arquivos auxiliares usada pelos reparadores. |
| `data/credits.txt` | Créditos originais do projeto. |
| `setup.exe` | Prévia BETA informativa; a instalação Windows é iniciada pelo arquivo Batch. |

Os arquivos auxiliares incluem **Data KNK**, **DataSense**, **DataSave**, **Tech Rider**, **Flash Boot** e **CRK**. Mantenha-os com o aplicativo; os inicializadores verificam a presença de arquivos obrigatórios.

**Os arquivos do programa ficam nos pacotes de Releases.** Este repositório mantém a página de apresentação no README.

## Compatibilidade: em quais computadores roda?

| Item | Informação disponível |
| --- | --- |
| Windows | Instalador PowerShell e interfaces Windows Forms em C#. Requer .NET Framework 4.7.2+ e o compilador C# do Framework. |
| Linux | Precisa de ambiente gráfico, Tcl/Tk (`wish`) e `xdg-open` para abrir links. |
| macOS | Precisa de Mac com as ferramentas `xcrun swiftc`, `sips` e `iconutil`. Os aplicativos são compilados localmente. |
| Processador (CPU) | Não há requisito mínimo medido nem lista de modelos Intel, AMD ou ARM validados. O desempenho influencia compilação, extração e abertura. |
| Placa de vídeo (GPU) | Não há lista de GPUs testadas individualmente. Os requisitos dos jogos e emuladores são separados dos requisitos deste catálogo. |
| Memória e armazenamento | Não há mínimos medidos. Reserve espaço para o pacote extraído, a compilação, os executáveis e os dados locais. |
| Internet | Usada para baixar o pacote, obter dependências ausentes e acessar os sites. A geração dos aplicativos usa os arquivos locais. |

Nesta publicação foram conferidos a estrutura do arquivo, os catálogos, os arquivos JSON, as logos e a sintaxe dos instaladores Shell. Os instaladores e as interfaces não foram executados nos três sistemas; não há validação para todos os modelos de computador.

## Quanto tempo pode demorar?

Em uma execução anterior, o criador relatou aproximadamente **50 segundos** e usou **1 a 3 minutos** como referência informal. A versão 3.5 compila dois aplicativos, então o tempo pode variar conforme o computador, as dependências disponíveis e a etapa. Ainda não há medições publicadas por configuração.

| Etapa | O que pode deixar mais rápido ou mais lento |
| --- | --- |
| Download do ZIP ou RAR | Velocidade da internet, servidor e condições da rede. |
| Extração | Processador, SSD ou HD e verificações de segurança do sistema. |
| Instalação e compilação | Compilador disponível, processador, armazenamento, permissões e verificações do sistema. |
| Primeira abertura | Carregamento dos catálogos, das imagens e dos componentes da interface. |
| Obtenção de dependências ausentes | Conexão e instalação do .NET ou das ferramentas exigidas pelo sistema. |
| Acesso às páginas do catálogo | Conexão e funcionamento de cada site. |

| Conexão | Como influencia |
| --- | --- |
| Wi-Fi lento | Pode aumentar o tempo do download, da obtenção de dependências e da navegação. |
| Wi-Fi rápido ou cabo | Pode reduzir o tempo dessas transferências. |
| Sem conexão, após baixar e preparar os requisitos | Os scripts de geração usam arquivos locais; os sites externos precisam de internet. |

**Uma internet melhor ajuda nas transferências e na navegação. Para extrair, compilar e carregar a interface, o computador tem maior influência.** O Flash Boot mostra uma medição de inicialização no Windows e Linux; não há uma tabela validada de minutos por CPU, GPU ou velocidade de Wi-Fi.

## Avisos do Windows

O Windows pode mostrar **“Fornecedor desconhecido”** ou **“O Windows protegeu o computador”** ao abrir arquivos sem assinatura ou reputação estabelecida. Confira a origem do download e os arquivos antes de decidir executar. Mantenha as proteções do sistema ativas.

A leitura do código não equivale a uma certificação de segurança e não abrange os sites externos acessados pelo catálogo.

## Problemas comuns

| Problema | O que conferir |
| --- | --- |
| `setup.exe` mostra uma mensagem BETA | Esse arquivo é uma prévia. Use **Installer Windows.bat** para gerar os aplicativos. |
| .NET Framework não encontrado | Use a página oficial oferecida pelo instalador e execute-o novamente após instalar o requisito. |
| O programa não abre ou fecha logo | Confirme que manteve a pasta completa e que as dependências estão disponíveis. Consulte também o histórico de proteção do sistema. |
| Arquivo auxiliar ou logo ausente | Execute o reparador do seu sistema. Se faltar `data` ou código-fonte, extraia o pacote completo novamente. |
| Erro de ícone numa instalação 3.5 antiga | Use **Update Existing Windows.bat**, feche os aplicativos e selecione a pasta 3.5 correta. |
| O instalador desapareceu | No Windows, ative **Itens ocultos**. Os auxiliares são ocultados após instalar. |
| Apareceu BUILD FATAL ERROR | Consulte **Read More** e envie a mensagem ao suporte. No Windows, o log de instalação fica em `%LOCALAPPDATA%/TrunGameFree35/Logs/build-windows.log`. |
| O link foi copiado, mas o navegador não abriu | Selecione **ABRIR** ou cole o endereço no navegador. |
| Uma página externa deixou de funcionar | Informe o aplicativo, a categoria e o endereço afetado. |
| Está demorando mais que o esperado | Identifique se a demora está no download, extração, compilação ou abertura; cada etapa depende de fatores diferentes. |

## Créditos e suporte

Ruros, MEGA GERSON, Gerson Speed Minecraft, Dash X, Game Fun Mega, Night Friends, Jan Jan Boy, BunJun Fun LKJ, JJNS, No Game, Yafek JKS, Makerzin, Animazin, Club OBC, Club 2017 Neus e Club Mega ++.

**Suporte:** [mega.gerson44888@gmail.com](mailto:mega.gerson44888@gmail.com).

Ao relatar um problema, informe a versão **3.5**, o aplicativo **Rom ou Emu**, o sistema operacional, a etapa em que ocorreu e a mensagem exibida.

Obrigado por acompanhar e apoiar o projeto!
