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

O LiteRT-LM é uma biblioteca de aprendizado de máquina que foi integrada ao AOSP (Android Open Source Project) para inferência em dispositivos Android.
Para permitir a execução de modelos de machine learning, como o gemma, diretamente no dispositivo sem depender de servidores remotos.


<img width="1289" height="729" alt="comando" src="https://github.com/user-attachments/assets/b0fd7817-6e2c-4717-8131-be9462fe581a" />

## Alteracoes na biblioteca com a versao principal

Fizemos alteracoes na versao v0.7.0 com arquivo da main para funcionar.

<img width="1105" height="839" alt="teste" src="https://github.com/user-attachments/assets/6b70ad8f-96a9-4299-b267-855b8b5b3886" />


https://github.com/google-ai-edge/LiteRT-LM/issues/607

## Audit2allow

O Audit2allow para ajustar as permissões de políticas de segurancas.

## Referencias

https://github.com/google-ai-edge/LiteRT-LM