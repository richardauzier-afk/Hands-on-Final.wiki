## Seja bem vinda(o) à nossa wiki do projeto final! 

### Integrantes da equipe e suas funções

- **Leila Caroline**: Engenheira de Integração de Notificações
- **Laiana Pinho**: Engenheira de ML e Protótipo
- **Paulo Araujo**: Engenheiro de Testes e Desempenho
- **Sarah Julia**: Engenheira de Build System
- **Richard Auzier**: Engenheiro de Serviço de Sistema

### Visão geral do projeto

- **Proposta:** Desenvolvimento de uma funcionalidade
que utiliza um modelo de linguagem (LLM) para gerar resumos
inteligentes offline das notificações recebidas no dispositivo.
Nesse sentido, o sistema não apresentará as notificações
somente de forma padrão, mas também irá gerar resumos
concisos, destacando as partes mais importantes e relevantes
da mensagem, sem sobrecarregar a interface.

- **Objetivo:** Utilizar o framework LiteRT-LM para resumir notificações em dispositivos Android. Fazendo uso de pré-filtragem, sistema de prioridade e agrupamento de mensagens


## Biblioteca do LiteRT-LM

O LiteRT-LM é uma biblioteca de inferência otimizada integrada ao AOSP (Android Open Source Project), projetada para executar modelos de linguagem diretamente no dispositivo, sem depender de servidores externos.

Ela permite rodar modelos como o Gemma de forma rápida, leve e totalmente offline.

Como o LiteRT-LM funciona no projeto?

No nosso sistema, o LiteRT-LM é responsável por:

- carregar o modelo LLM diretamente do dispositivo,

- processar o texto da notificação,

- gerar um resumo otimizado,

- retornar o resultado para o módulo de notificação.

Essa arquitetura elimina a necessidade de serviços online e garante que o resumo seja gerado mesmo sem internet.

## Obtenção do Código Fonte

Para iniciar o trabalho com o LiteRT-LM, foi realizado o processo de clonagem do repositório oficial seguido pela preparação do ambiente local com base na versão estável mais recente.

Primeiro, o repositório principal foi clonado diretamente do GitHub, permitindo acesso completo ao código fonte:

`git clone https://github.com/google-ai-edge/LiteRT-LM.git` <br>
`cd LiteRT-LM`


Em seguida, foram buscadas as tags disponíveis no repositório remoto. 

`git fetch --tags`


Com as tags atualizadas, foi selecionada a tag correspondente à versão estável mais recente. A partir dela, foi criada uma nova branch local destinada ao desenvolvimento. Essa versao precisou ser alterada com alguns arquivos da main para funcionar.

`git checkout -b <minha-branch> <tag-da-release, ex. "v0.7.0">`


Após esse processo, o ambiente local ficou configurado em uma branch própria derivada diretamente da versão estável do projeto.

## Instalação do Bazel

O projeto LiteRT-LM depende do Bazel para compilação e gerenciamento de build. A versão necessária é a 7.6.1, conforme definida na documentacao oficial.

## Deploy para Linux 

No Linux, o clang é utilizado para construir o LiteRT-LM. O objetivo é compilar o executável litert_lm_main, uma ferramenta de linha de comando, para rodar modelos na CPU.

Baixar o modelo: Antes de começar, é necessário fazer o download do arquivo .litertlm na seção de Modelos Suportados e Performance.

Definir o caminho do modelo:

export MODEL_PATH=<caminho para seu arquivo .litertlm>


Compilar o binário:

bazel build //runtime/engine:litert_lm_main


Executar o binário para rodar o modelo na CPU:

`bazel-bin/runtime/engine/litert_lm_main \` <br>
     `--backend=cpu \` <br>
     `--model_path=$MODEL_PATH` <br>


<img width="1289" height="729" alt="comando" src="https://github.com/user-attachments/assets/b0fd7817-6e2c-4717-8131-be9462fe581a" />

## Alterações na biblioteca com a versão principal

Realizamos modificações na versão v0.7.0, especialmente no arquivo principal (main), para garantir que consegueríamos utilizar. 


<img width="771" height="987" alt="parte1" src="https://github.com/user-attachments/assets/d099d663-90b0-4ece-9351-7a50ff2d39e4" />

<img width="720" height="674" alt="parteee2" src="https://github.com/user-attachments/assets/29293ac4-59c4-4d9f-9164-75e71651b45a" />

<img width="1105" height="839" alt="teste" src="https://github.com/user-attachments/assets/6b70ad8f-96a9-4299-b267-855b8b5b3886" />


https://github.com/google-ai-edge/LiteRT-LM/issues/607

## Audit2allow

O audit2allow foi utilizado para resolver bloqueios de segurança gerados pelo SELinux durante a execução local do LiteRT-LM no AOSP.
Quando o nosso módulo tentava acessar arquivos de modelo, executar inferência ou comunicar-se com serviços internos, o SELinux registrava mensagens avc: denied, impedindo o funcionamento correto.

Por que foi necessário?

O LiteRT-LM executa operações que não fazem parte das políticas padrão do Android, como:
- leitura e escrita em diretórios protegidos,

- carregamento de modelos no sistema,

- criação de processos auxiliares,

- comunicação entre serviços do framework.

Essas ações são bloqueadas por padrão, então precisávamos ajustar as permissões sem comprometer a segurança.

## Gerador de notificações

###  Implementação no AOSP: 

O objetivo principal é modificar o sistema operacional para interceptar notificacoes e processá-las. A lógica principal reside em duas partes do AOSP:
###  Notification Listener (NotificationManagerService.java):
- Responsável por aglutinar as notificacoes recebidas pelo sistema.
- Redirecionar os dados para o servico de processamento.

### Servico HelloJavaLib:
- Atua como uma ponte
- Este serviço é instanciado pelo Notification Listener e é responsável por chamar o LiteRT para gerar o resumo do texto.

Atenção: Qualquer alteração na lógica desses arquivos exige a recompilação completa do módulo ou da imagem do sistema.

## Compilação
Para gerar a imagem do sistema com as modificações, é necessário preparar o ambiente AOSP e compilar para o target específico

1. Inicializar o ambiente: No terminal, dentro da raiz do código:
<br> `source build/envsetup.sh` <br>
`brunch nio`  <br>

Aguarde até que o terminal exiba a mensagem de sucesso e o caminho da imagem gerada.

## Instalação
Após a compilação, o processo de instalação é via adb shell com o aparelho em modo Recovery.

1. Reiniciar em Recovery: Com o celular conectado via USB:
<br> `adb reboot recovery` <br>

2. Preparar o Dispositivo: Na tela do celular (Recovery Mode LineageOS):
- Toque em Apply Update.
- Selecione Apply from ADB.

3. Enviar a Imagem (Sideload): No terminal do computador e embarcar a imagem que tá salva no diretório.
<br> `adb sideload out/target/product/nio/lineage-21.0-20251117-UNOFFICIAL-nio.zip` <br>

4. Finalizar:
- Aguardar a transferência
- No celular, volatar ao menu principal e selecionar em Reboot System Now a opção "yes".

## Testes e Monitoramento
1. Conecte o celular via USB.

2. Verifique se o dispositivo está conectado:

`adb devices`

3. Envie os scripts para o celular:

`adb push monitor_llm.sh /sdcard/` <br>
`adb push analisa_monitor_llm.sh /sdcard/`

4. Dê permissão de execução (se necessário):

`adb shell chmod 755 /sdcard/monitor_llm.sh` <br>
`adb shell chmod 755 /sdcard/analisa_monitor_llm.sh`

5. Rode o monitoramento (Ctrl+C para parar quando quiser):

`adb shell sh /sdcard/monitor_llm.sh`

6. Rode a análise:

`adb shell sh /sdcard/analisa_monitor_llm.sh`

7. Veja o resultado:

`adb shell cat /sdcard/monitor_llm_resultado.txt`

8. (Opcional) Baixe o resultado para o PC:

`adb pull /sdcard/monitor_llm_resultado.txt`

## Referências

https://github.com/google-ai-edge/LiteRT-LM <br>
https://bazel.build/install <br>
https://man7.org/linux/man-pages/man1/audit2why.1.html <br>