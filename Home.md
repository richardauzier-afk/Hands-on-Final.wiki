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



<img width="1289" height="729" alt="comando" src="https://github.com/user-attachments/assets/b0fd7817-6e2c-4717-8131-be9462fe581a" />

## Alterações na biblioteca com a versão principal

Realizamos modificações na versão v0.7.0, especialmente no arquivo principal (main), para garantir que consegueríamos utilizar. 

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

## Referências

https://github.com/google-ai-edge/LiteRT-LM