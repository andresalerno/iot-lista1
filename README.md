### 1) TCP

Significa: transmission control protocol

#### Como funciona

É um protocolo orientado a conexão. Antes de enviar dados, cliente e servidor estabelecem uma conexão confiável

#### Características principais

- Garante entrega dos pacotes (se algum pacote se perder, ele é retransmitido)

- Garante ordem (os dados chegam na mesma ordem em que foram enviados)

- Faz controle de fluxo (evita sobrecarregar o receptor)

#### Exemplo

- navegar em sites (http/https), enviar emails (SMTP) e FTP

<img src="exerc3.png" alt="TCP"  height="500">

### 2) TCP Thread

- Esse termo geralmente é usado no contexto de programação (não é um protocolo oficial)

- Significa: usar threads (processos leves de execução) para lidar com conexões TCP

- Na prática:

    - em um servidor TCP, cada cliente conectado pode ser tratado por uma thread separada, permitindo múltiplos clientes ao mesmo tempo

    - Exemplo: um servidor de chat em que cada usuário tem sua própria thread para enviar/receber mensagens

    - Perceba que todos os clientes estão conectados no servidor

<img src="exerc5.png" alt="TCP Thread" height="500">

### 3) TCP 2-way

Pode ter duas interpretações comuns:

Comunicação bidirecional: TCP permite que tanto cliente quanto servidor enviem e recebam dados ao mesmo tempo (full-duplex).

Exemplo: numa videochamada, os dois lados podem enviar e receber áudio/vídeo simultaneamente.

Handshake simplificado: às vezes as pessoas falam “2-way handshake”, mas tecnicamente o TCP real usa 3-way handshake (SYN → SYN-ACK → ACK) para estabelecer conexão confiável.

O “2-way” pode ser uma simplificação incorreta ou usada em contextos didáticos.

<img src="tcp2way.png" alt="TCP 2 Way" height="500">

### 4) UDP

Significa: User Datagram Protocol.

Como funciona: É um protocolo não orientado à conexão. Não garante entrega, nem ordem. Ele apenas envia pacotes e “não se importa” se chegaram ou não.

Características principais:

Mais rápido e leve que o TCP.

Não tem retransmissão automática.

Não faz controle de fluxo.

Exemplo: Streaming de vídeo/áudio ao vivo, jogos online, VoIP.

<img src="exerc1.png" alt="UDP" height="500">