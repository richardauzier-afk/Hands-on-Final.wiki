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

**Presentes**: Laiana Pinho, Leila Caroline, Paulo Tiago e Sara Júlia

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

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Sarah Julia

**Resumo do trabalho**: 
- Testes com a Biblioteca LiteRT-LM
- Integrar a biblioteca LiteRT-LM ao sistema de build do Android (Soong): Laiana e Sarah

**Problemas encontrados e soluções tentadas**:
1. Faltavam Pastas de Bibliotecas Externas. Solução: Removemos essas bibliotecas do Android.bp por enquanto.
2. O git clone só trouxe bibliotecas ARM64, faltavam as bibliotecas x86_64 que nao estavam sendo encontradas durante o build. Solução: Baixamos o ZIP com as bibliotecas x86_64 do GitHub e copiamos para a pasta litert-lm dentro do aosp.
3. Sistema Tentava Compilar para o Computador (Host). Solução: Direcionamos a compilaçao so para o Android, não para Linux.

**Próximos passos**: Validar a presença da biblioteca no sistema de arquivos do emulador via ADB shell.

**Imagens dos resultados**: 
<img width="804" height="672" alt="image" src="https://github.com/user-attachments/assets/724466db-a2c9-4fc1-a99a-f78b3d581367" />
<img width="1221" height="206" alt="image" src="https://github.com/user-attachments/assets/2ee9b9cf-e08f-495e-9024-77e4ad2fcaac" />



## 10/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Leila Caroline, Sarah Júlia

**Resumo do trabalho**: Continuação da Integração a biblioteca LiteRT-LM ao sistema de build do Android (Soong), aparentemente o build nao funcionou no dia 08/10/2025

Dado os problemas encontrados com o Abseil, o nosso orientador Diogo decidiu compilar a biblioteca LiteRT em uma máquina Linux para a arquitetura do Android (ARM-64). O arquivo compilado foi inserido no Android e conseguimos realizar a inferência diretamente no celular. 


**Problemas encontrados e soluções tentadas**: O Abseil no AOSP só compila para HOST (Linux/Windows desktop), não para Android.

**Próximos passos**: Compilar o AOSP com a biblioteca compilada

**Imagens dos resultados**:


## 13/10/2025

**Presentes**: Richard Auzier, Leila Caroline

**Resumo do trabalho**: Leitura e estudo do manager de notificações

**Problemas encontrados e soluções tentadas**: 

**Próximos passos**: 

**Imagens dos resultados**:

## 15/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho, Sarah Julia

**Resumo do trabalho**: Leitura e estudo do manager de notificações (Richard);

Pesquisa sobre o funcionamento do pipeline de notificações no Android, envolvendo os componentes NotificationManager, NotificationManagerService e NotificationPresenter. Foi desenvolvida uma proposta de modificação no NotificationManagerService para agrupar notificações por aplicativo e exibir um resumo com a contagem total de mensagens recebidas. Atualmente, a modificação encontra-se em fase de integração, mas ainda não foi embarcada no dispositivo devido a erros de compilação no AOSP. (Paulo)

Criação de um sistema para incorporar o comando de inferência no AOSP. (Richard, Laiana e Sarah)

**Problemas encontrados e soluções tentadas**: Testar o novo servico no lineage



**Próximos passos**: Realizar o laboratório 4 e 12

**Imagens dos resultados**:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c94161b5-bcc5-4239-aa89-1e02ba135542" />


## 17/10/2025

**Presentes**: Richard Auzier, Paulo Araujo, Laiana de Pinho

**Resumo do trabalho**: 


**Problemas encontrados e soluções tentadas**: 

**Próximos passos**:

**Imagens dos resultados**: