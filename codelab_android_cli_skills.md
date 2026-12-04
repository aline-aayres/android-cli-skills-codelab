summary: Aprenda a instalar, configurar e acelerar o desenvolvimento Android diretamente pelo terminal utilizando o Android CLI e as Android Skills para agentes de IA.
id: android-cli-skills-codelab
categories: Android, CLI, AI Agents, Productivity
tags: android-cli, android-skills, gemini, terminal, devops
status: Published
author: Aline Ayres

# Codelab Android CLI e Android Skills: Desenvolvimento Android com Agentes de IA pelo Terminal

## 1. Introdução e Pré-requisitos
Duration: 03:00

O desenvolvimento Android tradicional depende fortemente da interface gráfica do Android Studio para gerenciar SDKs, configurar emuladores, compilar projetos e depurar falhas. Embora a IDE seja poderosa, esse fluxo pode ser pesado e cria atritos quando você deseja trabalhar rapidamente pelo terminal, automatizar tarefas em pipelines ou integrar **agentes de IA** (como Gemini CLI, Antigravity, Claude Code ou Cursor) ao seu ciclo de desenvolvimento.

O **Android CLI** e as **Android Skills** resolvem exatamente esse problema: oferecem uma interface de linha de comando unificada, rápida e *agent-friendly* para executar todo o ciclo de vida de um aplicativo Android sem precisar abrir a IDE.

### O que você vai aprender

* Como instalar e validar o ambiente com o **Android CLI** (`android info` e `android init`).
* Como criar projetos com `android create` e personalizar preferências globais com o arquivo `~/.androidrc`.
* Como gerenciar SDKs, criar e iniciar emuladores diretamente pelo terminal.
* Como compilar, instalar APKs e inspecionar a interface de forma enxuta.
* O que são **Android Skills** e como instalá-las para capacitar agentes de IA no seu projeto.
* Como conduzir um fluxo prático de desenvolvimento assistido por IA no terminal.

### Pré-requisitos

Antes de começar, certifique-se de ter:

* Sistema operacional **macOS**, **Linux** ou **Windows** (com WSL2 ou PowerShell).
* **JDK 17** ou superior instalado e configurado na variável `JAVA_HOME`.
* **Git** instalado na máquina.
* Acesso ao terminal com conexão à internet para download de pacotes.
* *(Opcional)* Um agente de código baseado em terminal instalado (ex.: Gemini CLI, Claude Code, Codex ou Antigravity) para a etapa prática final.

---

## 2. Instalação e Diagnóstico do Ambiente
Duration: 04:00

Nesta etapa, você vai instalar o **Android CLI** e verificar se todas as dependências do sistema estão prontas para compilar e executar aplicativos Android.

### Instalando o Android CLI

Escolha o método correspondente ao seu sistema operacional:

**macOS (Apple Silicon via script oficial):**
```bash
curl -fsSL https://dl.google.com/android/cli/latest/darwin_arm64/install.sh | bash
```

**Linux (x86_64 via script oficial):**
```bash
curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
```

**Atualizando uma instalação existente:**
```bash
android update
```

Positive
: Após a instalação via script, reinicie o terminal ou recarregue o perfil do seu shell (`source ~/.zshrc` ou `source ~/.bashrc`) para garantir que o binário `android` esteja no seu `PATH`.

### Verificando a instalação e diagnosticando o ambiente

Execute os comandos abaixo para confirmar que a ferramenta está acessível e inspecionar o JDK, as variáveis de ambiente, o Android SDK e os dispositivos conectados:

```bash
android --version
android info
```

A saída de `android info` exibirá os caminhos ativos do SDK e do Java configurados na máquina. Em seguida, inicialize os diretórios de configuração do Android CLI e instale a skill base `android-cli` para agentes de código:

```bash
android init
```

## 3. Criação de Projetos e Configuração `~/.androidrc`
Duration: 5

O Android CLI permite criar novos projetos Android diretamente pelo terminal e definir flags padrão para evitar repetições em cada comando.

### Criando um novo projeto

Use `android create` informando o pacote (`--name`) e o diretório de destino (`--output`):

```bash
android create --name=com.example.hellocli --output=./hello-android-cli
cd hello-android-cli
```

Para inspecionar os módulos, variantes e metadados do projeto gerado, execute:

```bash
android describe
```

### Configurando o arquivo `~/.androidrc`

O Android CLI não cria o arquivo de configuração automaticamente nem utiliza formato JSON. Em vez disso, ele lê um arquivo de texto chamado `.androidrc` localizado no **diretório home do usuário** (`~/.androidrc` no macOS/Linux ou `%USERPROFILE%\.androidrc` no Windows), onde cada linha representa uma flag global da CLI passada exatamente como no terminal:

```bash
cat << 'EOF' > ~/.androidrc
--sdk=/Users/$USER/Library/Android/sdk
--verbose
EOF
```

Para confirmar que o arquivo foi carregado sem avisos de sintaxe, execute:

```bash
android info
```

Negative
: Não insira JSON ou configurações específicas de build (`compileSdk`, `minSdk`) no `~/.androidrc`, pois o parser gerará erro (`Unrecognized subcommand`). No Linux, ajuste o caminho do SDK para `/home/$USER/Android/Sdk` conforme exibido na saída do `android info`.

## 4. Gerenciando SDKs e Emuladores pelo Terminal
Duration: 5

Esqueça a necessidade de abrir o *SDK Manager* ou o *Device Manager* apenas para baixar uma plataforma ou subir um dispositivo virtual.

### Gerenciando pacotes do SDK

Para listar os pacotes instalados e disponíveis:

```bash
android sdk list --all
```

Para instalar uma versão específica da plataforma Android:

```bash
android sdk install platforms/android-35
```

### Criar, listar, iniciar e parar um Emulador (AVD)

Use o conjunto de comandos `android emulator` para consultar os perfis disponíveis (`medium_phone`, `small_phone`, `medium_tablet`, `foldable_1_1`, `foldable_4_3`, `small_desktop`, `medium_desktop`, `large_desktop`), criar um dispositivo virtual e gerenciar sua execução pelo terminal:

```bash
# 1. Lista os perfis de dispositivos suportados
android emulator create --list-profiles

# 2. Cria um novo AVD a partir de um perfil (o nome do AVD segue o nome do perfil)
android emulator create medium_phone

# 3. Lista os emuladores configurados na máquina
android emulator list

# 4. Inicia o emulador e aguarda o boot completo
android emulator start medium_phone

# 5. Encerra a instância do emulador ao finalizar os testes
android emulator stop medium_phone
```

Positive
: Caso você já tenha um AVD chamado `medium_phone` criado anteriormente pelo Android Studio, o comando `create` exibirá um aviso informando que ele já existe. Nesse caso, basta iniciá-lo diretamente com `android emulator start medium_phone` ou criar outro perfil disponível da lista (como `small_phone`).

## 5. Build, Execução e Inspeção Rápida
Duration: 5

Com o projeto configurado e o emulador ativo, todo o ciclo de compilação, instalação e inspeção da tela acontece em poucos segundos.

### Compilando e executando o app

Para compilar a variante padrão (`debug`), implantar o APK via instalação incremental no emulador ativo e abrir a `MainActivity` automaticamente:

```bash
android run :app
```

Se desejar apenas compilar os artefatos ou instalar um APK já gerado sem abrir o aplicativo:

```bash
android build :app:assembleDebug
android install --apks=app/build/outputs/apk/debug/app-debug.apk
```

### Inspecionando layout e capturando tela

Para validar a hierarquia de elementos renderizados na tela atual em formato JSON ou capturar uma imagem do emulador:

```bash
# Exporta a árvore de elementos interativos da tela atual em JSON
android layout

# Captura uma screenshot da tela do emulador em PNG
android screen capture -o tela_atual.png
```

## 6. Introdução às Android Skills
Duration: 4

### O que são Android Skills?

Agentes de IA de propósito geral frequentemente cometem erros ao escrever código Android moderno: sugerem APIs depreciadas, ignoram boas práticas de gerenciamento de estado no Jetpack Compose ou não sabem operar ferramentas locais do ecossistema.

As **Android Skills** (mantidas oficialmente no repositório `android/skills`) são pacotes modulares de conhecimento, instruções estruturadas e fluxos de trabalho validados que ensinam agentes de código a operar como especialistas Android.

Cada *Skill* contém:

* **Diretrizes arquiteturais e boas práticas atualizadas** (ex.: Compose, Navigation, Room, Coroutines, Material 3).
* **Instruções de uso de ferramentas** (como operar o próprio `android` CLI para validar código).
* **Padrões de verificação** para que o agente compile, teste e corrija os próprios erros antes de entregar a resposta final.

### Explorando o catálogo de Skills

Você pode pesquisar e consultar as skills oficiais disponíveis diretamente pelo terminal:

```bash
android skills find compose
```

Entre as principais skills disponíveis no catálogo oficial, destacam-se:

* `android-cli`: Instalada automaticamente via `android init`; ensina o agente a usar os comandos do Android CLI (`build`, `run`, `layout`, `screen`) para verificar o próprio código.
* `jetpack-compose-performance`: Padrões modernos de UI declarativa, recomposição eficiente e boas práticas no Jetpack Compose.
* `android-architecture`: Guia oficial de arquitetura em camadas (UI, Domain, Data) e injeção de dependências com Hilt.

## 7. Instalando e Configurando Skills no Ambiente
Duration: 5

Nesta etapa, você vai adicionar skills ao seu ambiente para que qualquer agente compatível consiga utilizá-las automaticamente.

### Adicionando skills essenciais

Instale a skill de performance do Jetpack Compose usando `android skills add`:

```bash
android skills add jetpack-compose-performance
```

### Onde as skills são armazenadas?

Ao executar `android init` e `android skills add`, o CLI instala os arquivos `SKILL.md` nos diretórios de configuração reconhecidos pelos agentes compatíveis instalados na máquina (como Gemini CLI, Claude Code, Antigravity ou Cursor):

```text
~/.agents/skills/
├── android-cli/
│   └── SKILL.md
└── jetpack-compose-performance/
    └── SKILL.md
```

### Gerenciando skills instaladas

Para listar as skills ativas (inclusive filtrando por agente específico) e atualizá-las para a versão mais recente do repositório oficial:

```bash
android skills list
android skills list --agent=gemini
android skills update --all
```

Positive
: Caso precise remover uma skill que não utiliza mais, execute `android skills remove <id-da-skill>`.

## 8. Fluxo Prático com Agente de IA
Duration: 6

Agora vamos unir o **Android CLI** e as **Android Skills** em um fluxo real de desenvolvimento assistido por agente no terminal.

### Cenário prático

Abra o seu agente de IA favorito no terminal na raiz do projeto `hello-android-cli` (por exemplo, executando `gemini`, `claude` ou `codex`) e envie o seguinte prompt:

```text
Usando as Android Skills instaladas:
1. Crie uma tela em Jetpack Compose com um contador interativo e histórico das últimas 5 ações.
2. Siga as diretrizes de boas práticas e performance da skill jetpack-compose-performance.
3. Utilize o Android CLI (skill android-cli) para compilar o projeto e instalar o app no emulador ativo com android run :app. Em seguida, valide os elementos renderizados usando android layout.
```

### O que acontece nos bastidores?

1. **Carregamento de contexto:** O agente detecta automaticamente os arquivos `SKILL.md` de `jetpack-compose` e `android-cli`.
2. **Geração idiomática:** O código gerado utiliza `remember`, `mutableStateOf` ou `StateFlow` com *state hoisting* adequado e componentes Material 3 atualizados.
3. **Loop de autoverificação:** Em vez de apenas escrever o código e encerrar, o agente executa `android build` e `android test unit` pelo terminal.
4. **Correção autônoma:** Caso falte algum import ou ocorra erro de sintaxe, o agente lê a saída enxuta do CLI, ajusta o arquivo Kotlin e executa `android run` até confirmar que o aplicativo está rodando no emulador.

---

## 9. Conclusão e Próximos Passos
Duration: 02:00

Parabéns! Você configurou um ambiente moderno de desenvolvimento Android centrado no terminal e preparado para colaboração eficiente com agentes de IA.

### Resumo dos comandos principais

| Tarefa | Comando |
| :--- | :--- |
| Verificar ambiente e SDK | `android info` |
| Inicializar CLI e skill base | `android init` |
| Criar novo projeto | `android create --name=<pacote> --output=<dir>` |
| Gerenciar SDKs | `android sdk install platforms/android-35` |
| Criar e iniciar emulador | `android emulator create medium_phone` / `android emulator start medium_phone` |
| Compilar, instalar e abrir app | `android run :app` |
| Inspecionar UI e capturar tela | `android layout` / `android screen capture -o <arquivo>` |
| Buscar e instalar Android Skills | `android skills find <termo>` / `android skills add <id>` |

### Próximos passos

* **Explore a documentação oficial:** Acesse [developer.android.com/tools/agents/android-cli](https://developer.android.com/tools/agents/android-cli) para consultar todas as flags avançadas de build e diagnóstico.
* **Conheça o repositório de Skills:** Visite [github.com/android/skills](https://github.com/android/skills) para acompanhar novas skills oficiais.
* **Crie sua própria Skill interna:** Experimente criar um arquivo `SKILL.md` customizado documentando o Design System ou a arquitetura específica da sua empresa.
