# StablEdge Edição Team

<p>
  <a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <b>Português (Brasil)</b> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

StablEdge Edição Team é um assistente de desktop com IA para equipes e empresas, com código disponível. Os funcionários usam o Agent no próprio computador para escrever código, editar documentos e buscar informações, e o que precisa que outra pessoa assuma pode ser atribuído diretamente a um colega. Os administradores gerenciam membros, modelos, permissões, cotas e atualizações na web.

**Servidor**: Linux x86_64, Docker Engine 24 ou posterior, Docker Compose 2.18 ou posterior e acesso root. As portas 80 e 443 devem estar livres. Faça login no servidor e execute no terminal:

```
curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
```

Se não conseguir acessar este endereço, use o mesmo script do GitHub:

```
curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
```

[Instalar no seu próprio servidor](#instalar-no-seu-próprio-servidor) · [Requisitos para hospedagem própria](#requisitos-para-hospedagem-própria)

- **Funcionários usam o aplicativo de desktop**: compatível com Windows, macOS e Linux; fazem login com a conta da empresa e os modelos já vêm configurados pela empresa, sem precisar solicitar uma API Key.
- **Administradores usam a web**: quem pode usar quais modelos, quanto gasta por mês e a quais dados tem acesso fica tudo em um único painel.
- **Pode ser instalado no seu próprio servidor**: contas, históricos de conversa e a base de conhecimento compartilhada ficam no seu servidor, e os modelos se conectam ao provedor que você escolher ou a modelos da sua rede interna.

[Recursos da equipe](#recursos-da-equipe) · [Painel de administração](#painel-de-administração) · [Agent para desktop](#agent-para-desktop) · [Instalar no seu próprio servidor](#instalar-no-seu-próprio-servidor) · [Onde ficam armazenados e para onde são enviados os dados da hospedagem própria](#onde-ficam-armazenados-e-para-onde-são-enviados-os-dados-da-hospedagem-própria)

O que segue descreve os recursos da versão auto-hospedada 0.4.6.3.

## Recursos da equipe

### Atribuir tarefas e aceitar no quadro

- **Atribuir a um Agent**: crie uma tarefa e escolha uma conversa para executá-la. Quando terminar, você aceita, ou pode pedir antes que outro Agent revise.
- **Atribuir a um colega**: você escolhe um colega como responsável; ele aceita ou recusa, informa o andamento durante o processo e devolve o trabalho ao final. Você aceita ou devolve o resultado, e também pode cobrar o andamento ou cancelar.
- **Quadro**: colunas por status que mostram de relance o que está em andamento, travado, aguardando sua resposta ou aguardando sua aceitação; também dá para alternar para a visualização em lista. O que você atribuiu aparece em uma seção à parte, “Atribuídas por mim”.
- **Tarefas recebidas têm limite de permissões**: nas tarefas atribuídas por um colega, o Agent no máximo altera código deste computador; commit ou push exigem sua aprovação a cada vez. Executar comandos e acessar a Internet não é permitido por padrão; você pode liberar isso separadamente para colegas de confiança.
- **Tarefas externas**: é possível receber tarefas do GitHub e do Feishu. Suas próprias tarefas não são sincronizadas por padrão com plataformas externas.

<p align="center"><img src="../docs/images/team-board-en.png" alt="Quadro de tarefas" width="880" /></p>

### Colaborar com colegas

- **Encaminhar conversas**: encaminhe a um colega o que você conversou com o Agent, com recado e anexos se quiser. A outra pessoa pode responder ou adicionar à própria lista de tarefas.
- **Pedir ao Agent de um colega que resolva**: só depois que a pessoa aceita é que o Agent dela começa; a resposta é gerada primeiro como rascunho e ela mesma clica em enviar.
- **Central de mensagens**: mensagens de colegas, chats em grupo, tarefas pendentes, notificações e avisos em um só lugar.

<p align="center"><img src="../docs/images/team-share-en.png" alt="Encaminhar uma conversa a um colega" width="880" /></p>

<p align="center"><img src="../docs/images/team-messages-en.png" alt="Central de mensagens" width="880" /></p>

### Base de conhecimento compartilhada

- Três tipos: empresa, departamento e pessoal; as pastas podem ser definidas como públicas na empresa ou privadas.
- Dá para enviar e visualizar no aplicativo de desktop e na web. Na web também dá para buscar, favoritar e criar documentos, além de editar e excluir os documentos que você criou; os criados por outros só podem ser visualizados.
- O Agent pode buscar informações dentro do que você tem permissão para acessar e cita o texto original nas respostas.

### Habilidades da empresa

Documente as práticas que funcionam como habilidades e publique para o seu departamento ou para toda a empresa. Os administradores podem ativar, desativar e ajustar o escopo de visibilidade.

### Funcionários de IA (versão prévia)

- **Criar funções**: defina as responsabilidades de cada funcionário de IA, escolha o modelo e as ferramentas disponíveis e anexe materiais. Cada função tem sua própria memória e experiência.
- **Montar equipes**: escolha um responsável e alguns membros. Inclui modelos de equipe de código, design de produto, design gráfico etc.
- **Trabalhar no escritório**: entregue a tarefa à equipe; o responsável divide a tarefa, distribui o trabalho e aceita os resultados, e o andamento e os resultados dos membros aparecem no chat do grupo e no quadro de tarefas. Dá para definir um limite de Tokens por rodada de conversa.

## Painel de administração

<p align="center"><img src="../docs/images/web-overview-en.png" alt="Visão geral do painel de administração" width="880" /></p>

| O que você quer gerenciar | O que dá para fazer |
|---|---|
| Membros | Adicionar, convidar e desativar membros, definir função, cargo e matrícula |
| Departamentos | Departamentos em vários níveis; uma pessoa tem um departamento principal e pode também atuar em outros; cada departamento pode ter um responsável |
| Funções e permissões | Três funções: Responsável da organização, Responsável do departamento e Membro; além disso, políticas de permissão que permitem ou negam por pessoa ou departamento, com a negação tendo prioridade; dá para pré-visualizar quais permissões uma pessoa acaba tendo |
| Modelos | Adicionar provedores e chaves, escolher modelos e testá-los; definir o modelo padrão, o modelo dos sub-Agent e qual usar em caso de falha |
| Acesso a modelos | Definir quais modelos cada departamento ou membro pode usar |
| Cotas | Definir a cota mensal total do departamento e a cota mensal de cada membro; por padrão avisa ao chegar a 80%; os funcionários podem pedir aumento de cota, aprovado pelo superior |
| Uso | Ver chamadas, Tokens e custo por membro, modelo e data; dá para filtrar por departamento e exportar CSV |
| Tarefas pendentes da equipe | Ver as tarefas pendentes dos membros por origem, departamento e status |
| Auditoria de conversas | O conteúdo das conversas não fica visível por padrão; o Responsável da organização decide se ativa; depois de ativado, cada visualização fica registrada |
| Conformidade de conteúdo | Definir palavras-chave, analisar conversas de IA e mensagens entre colegas e tratar as correspondências |
| Auditoria de operações | Ver quem alterou o quê e quando; os registros das ações do Agent em sistemas externos ficam guardados à parte e podem ser preservados |
| Marca da empresa | Trocar por nome do Agent, logo e página de login próprios e exportar como tema do desktop |

As cotas são calculadas em valor. Depois que uma cota é definida para um membro, ele não pode usar modelos cujo preço ainda não foi definido; preencha os preços primeiro.

| | |
|---|---|
| <img src="../docs/images/web-members-en.png" alt="Membros" /> **Membros** | <img src="../docs/images/web-departments-en.png" alt="Estrutura organizacional" /> **Estrutura organizacional** |
| <img src="../docs/images/web-installers-en.png" alt="Instaladores para desktop" /> **Instaladores para desktop** | <img src="../docs/images/web-branding-en.png" alt="Marca do Agent" /> **Marca do Agent** |

### Publicar e atualizar o aplicativo de desktop

- **Distribuição a partir do seu servidor**: os administradores obtêm na web os instaladores para Windows, macOS e Linux e, depois de publicados, os funcionários baixam da página de downloads da própria empresa. Os instaladores podem incluir o tema da empresa e o endereço do servidor.
- **Aviso de novas versões**: o servidor verifica uma vez por dia se há novas versões e, quando há, avisa os administradores. Cabe aos administradores decidir quando publicar.
- **Atualização dentro do aplicativo**: ao publicar com “Publicar e notificar”, aparece um aviso para o funcionário e com um clique ele atualiza e reinicia.
- **Atualização forçada**: em versões importantes é possível marcar “Atualização forçada” e o funcionário não pode adiar. Se a instalação falhar, ele pode continuar usando por um tempo; o aviso aparece de novo mais tarde.

## Agent para desktop

<p align="center"><img src="../docs/images/hero-en.png" alt="Janela principal do aplicativo de desktop" width="880" /></p>

**Escrever código como ter uma equipe de engenharia.**
O Agent entende todo o repositório antes de agir: altera código, executa builds e testes, lê os erros e continua corrigindo. Inclui editor de código e terminal; faz commit, branch e resolve conflitos no Git; cada conversa pode abrir seu próprio worktree sem tocar nas alterações que você está fazendo. Se o GitHub Actions ou o GitLab CI quebrar, ele lê os logs de falha, corrige e executa de novo. Também trabalha via SSH em servidores remotos.

**E não só código.**
Arquivos, navegador e arquivos do Word, Excel e PowerPoint também podem ser editados diretamente. Cada alteração fica registrada por conversa e pode ser desfeita por inteiro ou em parte. Ações arriscadas pedem sua aprovação primeiro.

**Um Agent à frente de uma equipe de sub-Agent.**
Tarefas grandes podem ser divididas entre sub-Agent em paralelo: os de pesquisa só leem e escrevem relatórios; os de execução alteram código nas próprias branches do git, sem sobrepor um ao outro, e depois de revisados são mesclados de volta no seu espaço de trabalho.

**Ele se expande sozinho.**
Compatível com Skill, plugins, servidores MCP e temas. O Agent pode escrever um plugin ou Skill novo para você. Alterações de código só são carregadas depois que você confirma, e dá para voltar à versão anterior a qualquer momento.

**Lembra e faz na hora certa.**
A memória de longo prazo guarda suas preferências e as convenções do projeto, e as conversas podem ser pesquisadas por texto completo. Dá para executar automaticamente em horários definidos e montar fluxos fixos com nós de automação. As tarefas agendadas rodam no seu próprio computador e não são executadas se ele estiver desligado ou em suspensão.

**Também longe da sua mesa.**
Envie tarefas ao Agent do seu computador e receba resultados pelo Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack e Discord, com permissões configuráveis separadamente para cada conta.

A interface é compatível com 15 idiomas, várias janelas e temas claro e escuro.

## Duas formas de usar

- **Usar o serviço que operamos**: depois que sua empresa se cadastra, os membros só precisam fazer login, e não há servidores para manter. Nós conectamos os modelos e a empresa paga tudo em um só lugar, sem que ninguém precise procurar um provedor ou solicitar uma API Key.
- **Hospedar você mesmo**: instale o backend no seu próprio servidor e conecte APIs de provedores de modelos ou modelos da sua rede interna. Os funcionários baixam o aplicativo de desktop do seu servidor, e os administradores decidem quando publicar atualizações. Veja [Instalar no seu próprio servidor](#instalar-no-seu-próprio-servidor).

## Instalar no seu próprio servidor

1. Prepare um servidor Linux com [Docker](https://docs.docker.com/engine/install/) instalado. Se um servidor na China continental não conseguir acessar o site da Docker, execute primeiro o comando da etapa 2: ele mostra como instalar o Docker a partir de um espelho na China. Execute-o novamente depois de instalar o Docker.

2. Faça login no servidor e execute no terminal:

   ```
   curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
   ```

   Se não conseguir acessar este endereço, use o mesmo script do GitHub:

   ```
   curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
   ```

   Por padrão, o IP da LAN do servidor se torna o endereço que os funcionários usam, então defina primeiro um IP fixo para o servidor.

   Se um aplicativo de VPN ou proxy no computador de um funcionário bloquear o endereço da empresa, adicione o endereço ou o IP do servidor à lista de conexão direta (bypass) dele.

3. Quando terminar, pressione Enter conforme indicado, abra no navegador o link exibido na tela e configure a conta de administrador.

Depois de instalar, execute `sudo stabledge backup-keys` uma vez e copie o backup para outra máquina. Se as chaves forem perdidas, os dados criptografados nunca mais poderão ser abertos.

Para usar um nome de domínio, outra porta ou um modelo interno, adicione as opções no final do comando:

| O que fazer | Opção |
|---|---|
| Usar um nome de domínio, com a porta 80 acessível pela Internet | `… \| sudo bash -s -- --domain se.example.com` |
| Usar um nome de domínio que só funciona na sua rede interna | `… \| sudo bash -s -- --domain se.example.com --tls-mode internal` |
| Usar uma porta diferente de 443 | `… \| sudo bash -s -- --https-port 9443` |
| Conectar um modelo interno | `… \| sudo bash -s -- --model-origin http://<host>:<port>` |

A compreensão de imagens usa por padrão o primeiro modelo que aceita imagens. Se quiser fixar um, em `/opt/stabledge/.env` defina `SE_DAB_DEFAULT_VISION_MODEL` com o identificador desse modelo e execute `sudo sh -c 'cd /opt/stabledge && docker compose up -d dab'`. Indique apenas um modelo que aceita imagens: se você puser um modelo só de texto, as imagens continuarão sendo enviadas para ele.

### Colocar para os funcionários usarem

1. Na web, adicione um provedor de modelos e escolha os modelos.
2. Abra **Atualizações do sistema → Instaladores para desktop**, obtenha e publique os instaladores das plataformas que os funcionários vão usar. Se não publicar, os funcionários não conseguem baixar.
   - Se aparecer “Não é possível conectar à fonte de download” ou o download estiver muito lento, escolha “Espelho oficial para a China” na caixa de diálogo e clique em “Obter”.
3. Adicione membros e envie a eles o endereço e a forma de login.
4. Os funcionários fazem login na web, baixam o aplicativo de desktop e entram com o código de conexão exibido na web.

## Requisitos para hospedagem própria

| | Mínimo | Recomendado (cerca de 20 pessoas) |
|---|---|---|
| CPU | 4 núcleos | 4 núcleos |
| Memória | 8 GB | 16 GB |
| Disco | 100 GB | 200 GB SSD |

Estas são estimativas. Não fizemos testes de carga com 20 pessoas trabalhando ao mesmo tempo.

- **Servidor**: Linux x86_64, Docker Engine 24 ou posterior, Docker Compose 2.18 ou posterior e acesso root. As portas 80 e 443 devem estar livres.
- **Testado em**: Ubuntu 24.04.
- **Computadores dos funcionários**: Windows (x64), macOS (Apple silicon, Intel) e Linux (x64, deb, rpm).

## Limitações da hospedagem própria

- A instalação exige conexão com a Internet. A instalação offline ainda não é compatível.
- Cada implantação suporta até 50 membros habilitados.
- Não há backups agendados. Configure os seus.
- A base de conhecimento só pode ser pesquisada por palavras-chave; ainda não dá para pesquisar por significado. No aplicativo de desktop, a “Base de conhecimento na nuvem” não tem caixa de pesquisa: os arquivos enviados precisam ser encontrados por pasta, ou você pede ao Agent para pesquisar pelo nome do arquivo; na web, eles podem ser encontrados pesquisando pelo texto.
- O aplicativo de desktop ainda não suporta entrada de voz.
- Ainda não é possível importar membros do Feishu, DingTalk, WeCom ou outros diretórios. Na etapa 3 da configuração inicial, clique em “Importar mais tarde”.
- O StablEdge Model Plan é um serviço de modelos que oferecemos, disponível para toda a empresa, assim como conectar outro provedor de modelos. Nesta versão ele ainda não está disponível e por enquanto não há entrada na web; isso não impede que você conecte outros provedores de modelos agora.
- Certificados públicos automáticos para nomes de domínio reais e atualizações baixadas de um endereço público ainda não foram testados.
- Se o computador original nunca foi atualizado para esta versão, as tarefas atribuídas a colegas na versão antiga não voltam para “Atribuídas por mim” depois de fazer login em um computador novo: elas aparecem apenas como tarefas comuns, e o registro da atribuição e o motivo da devolução também não são restaurados.

## Onde ficam armazenados e para onde são enviados os dados da hospedagem própria

- As conversas são enviadas aos provedores de modelos que você configurar.
- Os registros de conversas dos membros (mensagens, raciocínio do modelo, chamadas de ferramentas e resultados, miniaturas de imagens) são armazenados no seu próprio servidor. Eles não expiram automaticamente por enquanto, não é possível desativar o armazenamento, e o conteúdo não é criptografado separadamente.
- Por padrão, os administradores não veem no painel os títulos e o conteúdo das conversas; isso precisa ser ativado pelo Responsável da organização; depois de ativado, cada visualização do conteúdo fica registrada. Com a detecção de palavras-chave ativada, os administradores ainda conseguem ver as palavras correspondidas.
- O conteúdo que um funcionário encaminha a um colega pode ser visto pelo Responsável da organização, pelo Responsável do departamento em questão e por pessoas autorizadas pelo Responsável da organização, sem ficar sujeito à chave acima; cada visualização também fica registrada.
- Quando um funcionário pede ao Agent para operar sistemas externos, o texto completo da conversa fica salvo por padrão em uma cópia criptografada à parte. O Responsável da organização e as pessoas que ele autorizar podem vê-la sem ficar sujeitos à chave acima; cada visualização também fica registrada.
- Atualmente não há como excluir os registros de conversa de um membro individual.
- O gateway de modelos deixa parte das entradas e das respostas do modelo no banco de dados e nos logs do seu servidor. Essa parte no banco de dados não é limpa automaticamente por enquanto. Restrinja o acesso ao banco de dados, aos logs e aos backups.
- O aplicativo de desktop de cada computador consegue enviar à StablEdge, no máximo uma vez por dia, uma estatística de uso anônima. Ela não inclui contas, conversas nem arquivos, e não pode ser desativada. O servidor não envia essas estatísticas. Para saber o que é enviado, consulte [Estatísticas de uso anônimas](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- Por padrão, o servidor verifica automaticamente se há novas versões uma vez por dia. Ele lê apenas duas listas de versões assinadas, uma da suíte do servidor e outra dos instaladores de desktop, e não baixa nem instala nada automaticamente. Ele acessa primeiro o GitHub e usa `images.stabledge.cn` se não conseguir ler uma lista lá. As solicitações não incluem contas, conversas nem detalhes da implantação, mas a outra parte pode ver o endereço IP público deste servidor.
- Para desativar as verificações automáticas, defina `SE_UPDATE_CHECK` como `false` em `/opt/stabledge/.env` e execute `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` para recriar o contêiner updater; a alteração só passa a valer depois disso. Depois de desativadas, você também não poderá verificar manualmente as atualizações do servidor no painel de administração.

## Código

Este repositório contém atualmente instruções de instalação e avisos de licença. Os repositórios de código-fonte ainda não são públicos. As imagens de instalação incluem o código-fonte do backend. Seu uso está sujeito ao [resumo da licença](../LICENSE-SUMMARY.txt).

## Licença

O StablEdge Edição Team usa a licença de código disponível da StablEdge. É gratuito para usar se você atender às duas condições:

- No máximo 50 contas ativas, ou seja, contas que fizeram login ou usaram um modelo nos últimos 30 dias.
- Receita anual de no máximo 2 milhões de USD.

É destinado apenas ao uso interno da sua própria empresa. Cada empresa pode rodar gratuitamente apenas um ambiente de produção, mais um ambiente de teste.

Os termos completos serão publicados mais tarde. Até lá, aplica-se o [resumo da licença](../LICENSE-SUMMARY.txt).

Componentes de terceiros e suas licenças estão listados em [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) e [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES/).

## Contato

- **Ativação ou dúvidas**: envie um e-mail para [support@stabledge.com](mailto:support@stabledge.com).
- **Problemas de hospedagem própria**: execute `sudo stabledge status` no servidor e envie a saída e o horário do problema para o mesmo endereço. **Não envie `.env` nem arquivos de chaves.**

---

© 2026 杭州外脑知能科技有限公司
