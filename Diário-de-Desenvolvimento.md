## 29/09/2025

**Presentes**: 

**Resumo do trabalho**: 

**Problemas encontrados e soluções tentadas**:

**Próximos passos**:

**Imagens dos resultados**:

## 01/10/2025

**Presentes**: 

**Resumo do trabalho**: 

- Instalação do AOSP no Moto G100: Paulo Tiago
- Estudo do aplicativo de referência Gallery: Laiana Pinho

**Problemas encontrados e soluções tentadas**:

**Próximos passos**:

**Imagens dos resultados**:

## 03/10/2025

**Presentes**: Laiana Pinho, Leila Caroline, Paulo Tiago e Sarah Júlia

**Resumo do trabalho**: 

- Realização da apresentação do primeiro ciclo: Planejamento inicial
- Conclusão dos Laboratórios de AOSP 2: Leila Caroline, Paulo Tiago

**Problemas encontrados e soluções tentadas**:

**Próximos passos**:

**Imagens dos resultados**:

## 06/10/2025

**Presentes**: Richard Auzier, Leila Caroline

**Resumo do trabalho**: 

- Atualização da wiki e do Diário de desenvolvimento: Leila Caroline e Richard Auzier
- Criação do Kanban com as atividades da equipe: Laiana Pinho 

**Problemas encontrados e soluções tentadas**:

**Próximos passos**:

**Imagens dos resultados**:


## 08/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Sarah Júlia

**Resumo do trabalho**: 
- Testes com a Biblioteca LiteRT-LM
- Integrar a biblioteca LiteRT-LM ao sistema de build do Android (Soong): Laiana e Sarah

**Problemas encontrados e soluções tentadas**:
1. Faltavam Pastas de Bibliotecas Externas. Solução: Removemos essas bibliotecas do Android.bp por enquanto.
2. O git clone só trouxe bibliotecas ARM64, faltavam as bibliotecas x86_64 que nao estavam sendo encontradas durante o build. Solução: Baixamos o ZIP com as bibliotecas x86_64 do GitHub e copiamos para a pasta litert-lm dentro do aosp.
3. Sistema Tentava Compilar para o Computador (Host). Solução: Direcionamos a compilação so para o Android, não para Linux.

**Próximos passos**: Validar a presença da biblioteca no sistema de arquivos do emulador via ADB shell.

**Imagens dos resultados**: 
<img width="804" height="672" alt="image" src="https://github.com/user-attachments/assets/724466db-a2c9-4fc1-a99a-f78b3d581367" />
<img width="1221" height="206" alt="image" src="https://github.com/user-attachments/assets/2ee9b9cf-e08f-495e-9024-77e4ad2fcaac" />



## 10/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Leila Caroline, Sarah Júlia

**Resumo do trabalho**: Continuação da integração a biblioteca LiteRT-LM ao sistema de build do Android (Soong), aparentemente o build nao funcionou no dia 08/10/2025

Dado os problemas encontrados com o Abseil, o nosso orientador Diogo decidiu compilar a biblioteca LiteRT em uma máquina Linux para a arquitetura do Android (ARM-64). O arquivo compilado foi inserido no Android e conseguimos realizar a inferência diretamente no celular. 


**Problemas encontrados e soluções tentadas**: O Abseil no AOSP só compila para HOST (Linux/Windows desktop), não para Android.

**Próximos passos**: Compilar o AOSP com a biblioteca compilada

**Imagens dos resultados**:


## 13/10/2025

**Presentes**: Richard Auzier, Leila Caroline

**Resumo do trabalho**: Leitura e estudo do Manager de notificações

**Problemas encontrados e soluções tentadas**: 

**Próximos passos**: 

**Imagens dos resultados**:

## 15/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Sarah Júlia

**Resumo do trabalho**: Leitura e estudo do manager de notificações (Richard);

Pesquisa sobre o funcionamento do pipeline de notificações no Android, envolvendo os componentes NotificationManager, NotificationManagerService e NotificationPresenter. Foi desenvolvida uma proposta de modificação no NotificationManagerService para agrupar notificações por aplicativo e exibir um resumo com a contagem total de mensagens recebidas. Atualmente, a modificação encontra-se em fase de integração, mas ainda não foi embarcada no dispositivo devido a erros de compilação no AOSP. (Paulo)

Criação de um sistema para incorporar o comando de inferência no AOSP. (Richard, Laiana e Sarah)

**Problemas encontrados e soluções tentadas**: Testar o novo servico no lineage



**Próximos passos**: Realizar o laboratório 4 e 12

**Imagens dos resultados**:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c94161b5-bcc5-4239-aa89-1e02ba135542" />

**Problemas encontrados**: 

Tudo é muito específico para conseguir rodar a LLM com Bazel.

`Starting local Bazel server and connecting to it...`
`INFO: Reading 'startup' options from /home/devtitans-1/LiteRT-LM/.bazelrc: --windows_enable_symlinks`
`INFO: Options provided by the client:`
`Inherited 'common' options: --isatty=1 --terminal_columns=115`
`INFO: Reading rc options for 'build' from /home/devtitans-1/LiteRT-LM/.bazelrc:`
`Inherited 'common' options: --experimental_repo_remote_exec --experimental_repo_remote_exec --noenable_bzlmod`
`INFO: Reading rc options for 'build' from /home/devtitans-1/LiteRT-LM/.bazelrc:`
`'build' options: --define=resolve_symbols_in_exec=true --repo_env=USE_PYWRAP_RULES=True --copt=-DGRPC_BAZEL_BUILD --host_copt=-DGRPC_BAZEL_BUILD --action_env=GRPC_BAZEL_RUNTIME=1 --repo_env=PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=upb --action_env=PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=upb --repo_env=RULES_PYTHON_ENABLE_PYSTAR=0 --define framework_shared_object=true --define tsl_protobuf_header_only=true --define=allow_oversize_protos=true --spawn_strategy=standalone -c opt --announce_rc --define=grpc_no_ares=true --noincompatible_remove_legacy_whole_archive --features=-force_no_whole_archive --host_features=-force_no_whole_archive --enable_platform_specific_config --define=with_xla_support=true --config=short_logs --experimental_cc_shared_library --experimental_link_static_libraries_once=false --incompatible_enforce_config_setting_visibility --config=v2 --config=litert_prefixes`
`INFO: Found applicable config definition build:short_logs in file /home/devtitans-1/LiteRT-LM/.bazelrc: --output_filter=DONT_MATCH_ANYTHING`
`INFO: Found applicable config definition build:v2 in file /home/devtitans-1/LiteRT-LM/.bazelrc: --define=tf_api_version=2 --action_env=TF2_BEHAVIOR=1`
`INFO: Found applicable config definition build:litert_prefixes in file /home/devtitans-1/LiteRT-LM/.bazelrc: --define=litert_prefixes=external/org_tensorflow/`
`INFO: Found applicable config definition build:linux in file /home/devtitans-1/LiteRT-LM/.bazelrc: --action_env=CC=clang --action_env=CXX=clang++ --host_copt=-w --copt=-Wno-all --copt=-Wno-extra --copt=-Wno-deprecated --copt=-Wno-deprecated-declarations --copt=-Wno-ignored-attributes --copt=-Wno-array-bounds --copt=-Wunused-result --copt=-Werror=unused-result --copt=-Wswitch --copt=-Werror=switch --copt=-Wno-gnu-offsetof-extensions --define=PREFIX=/usr --define=LIBDIR=$(PREFIX)/lib --define=INCLUDEDIR=$(PREFIX)/include --define=PROTOBUF_INCLUDE_PATH=$(PREFIX)/include --cxxopt=-std=c++20 --host_cxxopt=-std=c++20 --config=dynamic_kernels --experimental_guard_against_concurrent_changes --copt=-mavx2`
`INFO: Found applicable config definition build:dynamic_kernels in file /home/devtitans-1/LiteRT-LM/.bazelrc: --define=dynamic_loaded_kernels=true --copt=-DAUTOLOAD_DYNAMIC_KERNELS`
`DEBUG: /home/devtitans-1/.cache/bazel/_bazel_devtitans-1/52eb035e06286f460eeccf2f8231df3c/external/local_xla/third_party/py/python_repo.bzl:156:14:`
`HERMETIC_PYTHON_VERSION variable was not set correctly, using default version.`
`Python 3.10 will be used.`
`To select Python version, either set HERMETIC_PYTHON_VERSION env variable in`
`your shell:`
`export HERMETIC_PYTHON_VERSION=3.12`
`OR pass it as an argument to bazel command directly or inside your .bazelrc`
`file:`
`--repo_env=HERMETIC_PYTHON_VERSION=3.12`
`DEBUG: /home/devtitans-1/.cache/bazel/_bazel_devtitans-1/52eb035e06286f460eeccf2f8231df3c/external/local_xla/third_party/py/python_repo.bzl:82:14: !!!Using pywrap rules instead of directly creating .so objects!!!`
`DEBUG: /home/devtitans-1/.cache/bazel/_bazel_devtitans-1/52eb035e06286f460eeccf2f8231df3c/external/local_xla/third_party/py/python_repo.bzl:87:10:`
`=============================`
`Hermetic Python configuration:`
`Version: "3.10"`
`Kind: ""`
`Interpreter: "default" (provided by rules_python)`
`Requirements_lock label: "@python_version_repo//:requirements_lock_3_10.txt"`
`=====================================`
`DEBUG: /home/devtitans-1/.cache/bazel/_bazel_devtitans-1/52eb035e06286f460eeccf2f8231df3c/external/org_tensorflow/third_party/repo.bzl:132:14:`
`Warning: skipping import of repository 'build_bazel_apple_support' because it alr`

## 17/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Sarah Júlia, Leila Caroline.

**Resumo do trabalho**: Leitura e estudo do manager de notificações


**Problemas encontrados e soluções tentadas**: 

**Próximos passos**:

**Imagens dos resultados**:

## 20/10/2025

**Presentes**: Richard Auzier, Laiana de Pinho, Paulo Araújo, Sarah Julia, Leila Caroline 

**Resumo do trabalho**:
Laiana: Modificação do HelloJavaLib para colocar o prompt de resumo para o Modelo Gemma.
Modificação do NotificationListener para colocar o processo do sistema de resumo de IA dentro do fluxo de notificações do Android. 

**Problemas encontrados e soluções tentadas**: 
Laiana: Problema 1: Ao tentar compilar o SystemUI após adicionar a dependência da HelloJavaLib no `Android.bp`, o compilador não conseguia encontrar a classe. 

**Solução**: Copiar o arquivo `HelloJavaLib.java` **diretamente para dentro** do código-fonte do SystemUI, logo HelloJavaLib compilada junto com SystemUI no mesmo módulo, eliminando problemas de visibilidade entre partições.
Problema 2: Conflito de Pacote Java. No diretório físico estava hello_java_lib (com underscore) e no pacote java havia declarado: package br.edu.ufam.icomp.devtitans.hellojavalib; (sem underscore) Solução: Criar diretório com nome correto: hellojavalib/ (sem underscore) e 
Garantir que o import corresponde ao pacote declarado.


**Próximos passos**: Testar a nova Biblioteca

**Imagens dos resultados**:

## 22/10/2025

**Presentes**: Laiana de Pinho, Paulo Araújo, Leila Caroline, Sarah Julia

**Resumo do trabalho**:
Paulo: Teste do método _postSummaryNotification_, de _NotificationListener.java_
Este teste serviu para validar o método _postSummaryNotification_, adicionado em _NotificationListener.java_, o qual seria responsável por juntar (resumir) notificações de um mesmo aplicativo, a fim de demonstração de manipulação dos métodos responsáveis pelas notificações na interface gráfica do Android. O teste foi bem sucedido, como pode ser comprovado na imagem abaixo e pelos logcats da aplicação.

**Problemas encontrados e soluções tentadas**: 



**Próximos passos**: Testar o resumo diretamente na barra de notificação do aplicativo (atualmente o resumo é feito diretamente na camada de sistema).

**Imagens dos resultados**:
![summaryNotification](https://github.com/user-attachments/assets/e1471140-d10b-48de-b4e3-9f4ee0753f24)

## 29/10/2025

**Presentes**: Laiana de Pinho, Sarah Julia, Richard Auzier

**Resumo do trabalho**:


**Problemas encontrados e soluções tentadas**: 
Problemas com Policy por causa do exec, porque compilamos somente o binário.
A solução que usamos foi alterar a política de segurança o audit2allow.
Alteramos os arquivos: domain.te
Caminho: system/sepolicy/

**Imagens dos resultados**:
<img width="711" height="520" alt="audit2allow" src="https://github.com/user-attachments/assets/d0b1dd95-945c-45ef-b161-a5fe34e9f17d" />

**Próximos passos**: 


## 31/10/2025

**Presentes**: Laiana de Pinho, Paulo Araujo , Richard Auzier

**Resumo do trabalho**: Laiana e Paulo:
Integração da biblioteca do _Hello_Java_Lib_ com o Notification Listener da SustemUi no MotoG100.


**Problemas encontrados e soluções tentadas**: 
Problemas de permissão para executar a pasta da inferência no MotoG100.

**Próximos passos**:

**Imagens dos resultados**:
<img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/26aaafc1-634a-405b-a179-9add5514a786" />

## 03/11/2025

**Presentes**: Laiana de Pinho, Paulo Araujo , Richard Auzier

**Resumo do trabalho**: Laiana e Paulo: 
Tentativa de Resolução de problemas da Integração da biblioteca do Hello_Java_Lib com o Notification Listener.


**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

## 05/11/2025

**Presentes**: Richard Auzier, Leila Caroline, Paulo, Laiana, Sara

**Resumo do trabalho**: Criação dos slides, ajustes nos slides, ajustes no cronograma, apresentação.

**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

## 10/11/2025

**Presentes**: Paulo, Laiana, Sara, Leila

**Resumo do trabalho**: 

**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

**Imagens dos resultados**:
<img width="942" height="1016" alt="system_data_file_error" src="https://github.com/user-attachments/assets/cf0d48ae-778b-4844-bcb7-a3069229e9fe" />

## 12/11/2025

**Presentes**: Paulo, Laiana, Sarah

**Resumo do trabalho**: 
Laiana: Criação de um novo aplicativo de teste que permite criar notificações personalizadas na barra de status do Android com qualquer texto que colocarmos. Testes de refinamento com a LLM; 

Paulo: Testes de refinamento com a LLM;

**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

**Imagens dos resultados**:
![photo_4947469710299695961_y](https://github.com/user-attachments/assets/a0768b23-e8d2-4b46-92d7-7bc4a4534bf0)

## 17/11/2025

**Presentes**: Paulo, Laiana, Sarah, Richard

**Resumo do trabalho**: 
Laiana e Paulo: Refinamento da Saída de Resumo: Ajustes na HelloJavaLib para melhorar a qualidade/precisão do resumo gerado pelo modelo.
Sarah:Revisando a wiki para melhorar a clareza e a estrutura do texto.


**Problemas encontrados e soluções tentadas**: O modelo possui um limite de tokens (ou context window) e, por isso, não suporta um grande volume de instruções e parâmetros via prompt.


**Próximos passos**:

**Imagens dos resultados**:
<img width="549" height="1280" alt="image" src="https://github.com/user-attachments/assets/44d639f7-1b7f-486f-8a39-755b55ef40b6" />


## 19/11/2025

**Presentes**: Paulo, Laiana, Richard, Sarah

**Resumo do trabalho**: 
Laiana e Paulo: Continuação do Refinamento da Saída de Resumo: Ajustes na HelloJavaLib para melhorar a qualidade/precisão do resumo gerado pelo modelo.
Sarah:Revisando a wiki para melhorar a clareza e a estrutura do texto.


**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

**Imagens dos resultados**:


## 24/11/2025

**Presentes**: Paulo, Laiana, Richard, Sarah, Leila

**Resumo do trabalho**: Organização da wiki, do repositório e confecção dos slides
Leila: Realização dos testes de Performance.


**Problemas encontrados e soluções tentadas**: 


**Próximos passos**:

**Imagens dos resultados**:


