# receitas_para_whatsapp-web.js
Lista de receitas para uso na biblioteca 


## Escuta (Para impressão do ID = número e conteúdo da conversa para captação)

    const { Client } = require('whatsapp-web.js');
    const qrcode = require('qrcode-terminal');
    
    const client = new Client();
    
    client.on('qr', (qr) => {
        qrcode.generate(qr, { small: true });
    });
    
    client.on('ready', () => {
        console.log('Canal de escuta ativo.');
    });
    
    client.on('message', (msg) => {
        console.log(`Mensagem recebida de: ${msg.from}, Conteúdo: ${msg.body}`);
    });
    
    client.initialize();
