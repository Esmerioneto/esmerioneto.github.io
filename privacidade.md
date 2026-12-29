---
title: Política de Privacidade
permalink: /privacidade
---

# Política de Privacidade do GFF

**Última atualização:** 29 de dezembro de 2026

O GFF (Gestor Financeiro Familiar) é um aplicativo de Android para organizar as finanças da família. Esta política explica quais dados ele usa, onde ficam e como você os controla.

**Responsável:** Esmerio Neto
**Contato:** esmerioneto@gmail.com

## Resumo

- Seus dados ficam no seu celular. O GFF não tem servidor próprio, e o responsável pelo app não recebe nem consegue ver seus dados.
- O app não tem anúncios nem ferramentas de rastreamento ou estatística.
- Os dados só saem do celular quando você pede (ao fazer backup, exportar, trocar arquivos com a família ou consultar um cupom fiscal) ou, se você ligar a sincronização com a família, de forma automática pelo seu Google Drive.

## Dados que o app guarda no celular

- **Conta no app:** nome, login e uma versão embaralhada (hash) da senha e do código de recuperação. A senha e o código não são guardados.
- **Dados financeiros que você registra:** contas, saldos, lançamentos, cartões (nome, bandeira, limite e os 4 últimos dígitos, nunca o número completo), faturas, metas, contas a pagar e a receber e as observações que você escrever nelas.
- **Família:** nome da família, participantes e quem fez cada alteração.
- **Comprovantes:** as fotos e os PDFs que você anexar a um lançamento. As fotos são guardadas sem os dados escondidos da câmera, como o local. Ficam só neste celular e nos seus backups; não vão para os outros celulares da família.
- **Lojas:** o CNPJ e o nome que você der às lojas dos cupons lidos.

Esses dados ficam na área privada do app, que o Android isola dos outros aplicativos. O banco de dados também é criptografado, com uma chave criada neste celular e protegida pelo sistema de chaves do Android. Essa chave não vai para os backups nem para os outros celulares da família. Se o Android não conseguir criptografar os dados, o app avisa, continua funcionando e tenta de novo na próxima vez que abrir. Mantenha o celular com bloqueio de tela.

## Permissões

- **Câmera:** para ler o QR Code de cupons fiscais, de Pix e de convites da família e o código de barras de boletos. As imagens são analisadas no próprio celular e não são guardadas nem enviadas.
- **Fotos e arquivos:** só o arquivo que você escolher, para ler um cupom, um Pix ou um boleto, importar um extrato, restaurar um backup, anexar um comprovante ou receber dados da família.
- **Biometria:** opcional. A conferência é feita pelo Android; o app não recebe sua digital nem seu rosto.
- **Notificações:** para avisar de contas a vencer. Os avisos são criados no próprio celular.
- **Internet:** só para o Google Drive, para a consulta de cupons fiscais e para procurar e baixar versões novas do app.
- **Instalar apps:** só para instalar a versão nova do próprio GFF, quando você tocar em "Atualizar". O Android pede a sua confirmação.

## Google Drive (opcional)

Se você conectar sua conta Google, o app:

- pede acesso **apenas aos arquivos que ele mesmo criar** no seu Drive e aos que você escolher na tela do Google, e não vê seus outros arquivos;
- envia **backups criptografados** com a senha que você escolher;
- envia **exportações** quando você pedir. Esses arquivos **não são criptografados**, para você poder abri-los em uma planilha;
- **só se você convidar alguém pelo Google ou ligar outro celular da família**, mantém no seu Drive um arquivo criptografado com os dados da família e o atualiza sozinho, ao abrir o app e depois de cada alteração. O app libera esse arquivo, só para leitura, **a quem tiver o link dele** e para a conta Google das pessoas ligadas a você, e lê o arquivo delas. O link não aparece em buscas e só é passado nos QR Codes que você mostra. Quem tiver só o link consegue baixar o arquivo, mas não consegue ler os dados sem a chave da família;
- guarda no celular o **endereço** de e-mail da sua conta Google e o das pessoas ligadas a você (por exemplo, nome@gmail.com). Cada um vê o endereço do outro, para saber com quem está compartilhando. O app não tem acesso às mensagens de ninguém;
- guarda no celular a autorização de acesso, protegida pelo sistema de chaves do Android.

O uso que o GFF faz das informações recebidas das APIs do Google segue a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), inclusive os requisitos de Uso Limitado. Esses dados não são vendidos, não são usados para publicidade nem para treinar modelos de inteligência artificial, e não são lidos por pessoas.

Os arquivos no Drive também seguem a [Política de Privacidade do Google](https://policies.google.com/privacy).

## Cupons fiscais

Ao ler um cupom, o app abre a página da Secretaria da Fazenda (Sefaz) do estado indicada no QR Code. A Sefaz recebe o código do cupom e os dados comuns de qualquer acesso à internet, como o endereço IP. Alguns estados ainda usam páginas sem conexão segura (http). O tratamento desses dados segue as regras de cada Sefaz.

## Atualizações do app

Ao ser aberto ou desbloqueado, no máximo a cada 6 horas, o app consulta uma página do GFF no GitHub para saber se há versão nova. O GitHub recebe os dados comuns de qualquer acesso à internet, como o endereço IP, e nenhum dado seu do app. A versão nova só é baixada se você tocar em "Atualizar". O tratamento desses dados segue a [Declaração de Privacidade do GitHub](https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement).

## Compartilhamento com a família

Quem entra na família pelo seu convite passa a ter uma cópia dos dados financeiros da família no próprio celular. O arquivo trocado entre os celulares é criptografado, e a chave está no QR Code do convite. No convite pelo Google, o mesmo código também leva o link do arquivo: **quem fotografar o convite consegue ver os dados da família**, mesmo depois de ele vencer no app. Mostre-o só pessoalmente e a quem deve ter acesso.

Na sincronização pelo Google Drive, você pode parar de compartilhar em Perfil da Família, tocando no nome da pessoa e em "Parar de sincronizar": o arquivo liberado por link é apagado, e outro, com outro link, passa a ser usado. O administrador também pode remover a pessoa da família, o que troca ainda a chave usada para proteger os dados novos. Desconectar a conta Google não apaga o arquivo do Drive: para isso, apague a pasta "GFF Sincronização".

Quem já recebeu os dados continua com a cópia dele, mesmo que você apague a sua. Arquivos enviados por aplicativos de mensagem ou e-mail também seguem as regras desses serviços.

O responsável pelo app não vende nem compartilha dados com terceiros.

## Por quanto tempo e como apagar

Os dados ficam no celular até você apagá-los. Lançamentos excluídos no app deixam de aparecer, mas continuam no histórico interno. Para apagar tudo:

1. **No celular:** desinstale o app ou use "Limpar dados" nas configurações do Android.
2. **No Google Drive:** apague as pastas "GFF Backups", "GFF Exportações" e "GFF Sincronização" e esvazie a lixeira.
3. **Acesso ao Google:** toque em "Desconectar conta" no app ou remova o GFF em [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

Sem backup, os dados apagados não podem ser recuperados, nem pelo responsável pelo app.

## Seus direitos

A Lei Geral de Proteção de Dados (Lei nº 13.709/2018) garante direitos como acessar, corrigir, levar para outro serviço e apagar seus dados. Como eles ficam com você, isso é feito no próprio app: consulte e corrija nas telas, exporte em Segurança e apague como descrito acima. Para dúvidas, use o contato no início desta página.

## Crianças e adolescentes

O app não é voltado a menores de 18 anos.

## Mudanças nesta política

Mudanças serão publicadas nesta página, com a nova data de atualização.

[Voltar à página inicial](/)
