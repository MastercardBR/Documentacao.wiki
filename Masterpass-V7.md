# Integração comerciante Masterpass

Versão 7 (mais recente)

03 de maio de 2018


## Começar

* * *

### Visão geral


Masterpass agiliza o checkout com uma maneira rápida, intuitiva e segura para que os consumidores paguem em seu site, através de seu aplicativo, ou em sua loja. Uma única conta pode ser usada em qualquer lugar onde Masterpass é aceito, através de milhares de comerciantes on-line e milhões de lojas em todo o mundo.



Use esta documentação para começar a incorporar o Masterpass em sua experiência web e mobile de compra. Seu projeto Masterpass no portal MasterCard Developers inclui os itens que você vai precisar para integrar Masterpass em sua solução. [Efetue login na](https://developer.mastercard.com/account/log-in) conta de desenvolvedores da MasterCard para recuperar sua ID de checkout, a chave pública de sandbox e o arquivo. p12. Se você não tiver uma conta de desenvolvedores MasterCard, vá para o portal de desenvolvedores da MasterCard e [Cadastre-se](https://developer.mastercard.com/account/sign-up?referrer=masterpass&amp;locale=en), seguindo as etapas do nosso [Guia de embarque](https://developer.mastercard.com/documentation/masterpass-merchant-onboarding) para iniciar o processo para ter acesso ao nosso ambiente de produção.



\* \* Nota: \* \* Este documento abrange os passos necessários para integrar Masterpass v7 a partir de uma perspectiva mercante. A documentação V6 não é mais fornecida neste site, como todas as novas integrações devem ser feitas usando v7. Se você tiver uma integração V6 existente e tiver dúvidas sobre o uso V6, entre em contato com o suporte a curto prazo. A longo prazo, você deve considerar a migração para v7-consulte nosso [Guia de migração](/page/migration-guide-for-masterpass-checkout-merchants-and-psps-moving-to-the-v7-api) para obter detalhes.



Se você é um provedor de serviços de pagamento, consulte [Masterpass checkout Integration para provedores de serviços](https://developer.mastercard.com/documentation/masterpass-integration-psp) para obter detalhes do trabalho de integração do ponto de vista da PSP (você pode precisar se referir a ambos os documentos, dependendo da natureza da integração).



**Países/localidades**



Masterpass Merchant API v7 ainda não é suportado na produção de todos os locais. Se o seu site comerciante destina-se a operar em qualquer um dos seguintes países (que **não** são suportados atualmente) você deve entrar em contato com [merchant\_integration@masterpass.com](mailto:Merchant.Integration@masterpass.com) para aconselhamento:


- China, Croácia, Dinamarca, Estónia, Cazaquistão, Kuwait, Letónia, Líbano, Lituânia, Luxemburgo, Nigéria, Omã, Sérvia, Eslovénia, Qatar, Sri Lanka, Vietname.



O suporte para mais países na produção está chegando em breve (e todos os países são suportados em sandbox para integração e testes). Para ver uma lista dos países com suporte e quando o suporte foi adicionado, consulte os [países habilitados para a nova página de experiência da Web](/page/countries-enabled-for-the-new-web-experience) .


## Soluções de checkout

* * *


Masterpass fornece duas opções de checkout, checkout padrão e check-out expresso:


- **Padrão checkout** -a interface do usuário Masterpass é exibida para que os consumidores possam efetuar login em sua carteira Masterpass para selecionar um cartão de pagamento (e os detalhes de remessa quando aplicável).
- **Express Checkout** -os consumidores podem optar por ' par ' cartão de pagamento e detalhes de envio de sua carteira Masterpass com o seu site mercante. Uma vez feito isso, permite checkouts subsequentes mais rápidos sem efetuar login em Masterpass cada vez. Os consumidores podem emparelhar sua carteira com vários sites mercantes e revogar emparelhamentos a qualquer momento.



Estes são descritos em mais detalhes abaixo. Note que o check-out expresso não está disponível em todos os países.


### Checkout padrão




Standard checkout agiliza a sua experiência de pagamento com uma maneira rápida para os consumidores a check-out, sem ter que digitar detalhes do cartão sensível e informações de endereço em seu site. Os consumidores permanecerão no contexto de sua experiência do pagamento, terminando o checkout em seu Web browser ou em uma aplicação nativa do Ios ou do Android nor dispositivo móvel.





![[Image: Standard Checkout Experience]](/media/e3/d3/ff50f65f44b7b33e822900028b8e/5-standard-checkout-experience-wireframe.png)


#### Opções de implementação


Dependendo se você receberá dados de pagamento do consumidor ou não, há duas maneiras de implementar o checkout padrão:


- Para os comerciantes que estão lidando com dados PCI, você está livre para integrar com as nossas APIs e receber todos os dados PCI DSS de volta de Masterpass onde você pode processar uma transação usando os dados recebidos.
- Para os comerciantes que estão desmirando dados PCI, você pode usar o checkout padrão para iniciar o checkout, recuperar informações de transporte do consumidor e detalhes da transação; os detalhes da transação podem ser passados para o provedor de serviços para concluir o checkout e processar o pagamento.



Para obter mais informações, consulte [PCI DSS](https://www.pcisecuritystandards.org).



![Standard Checkout for PCI DSS merchant](/media/bc/2f/c1e33c1e48a4afbd9b0d10be791e/standard-pci.png)



Para começar com o checkout padrão, você deve concluir o seguinte:


- Adicione o botão Masterpass à sua página de checkout.
- Chame o serviço paymentData usando o Masterpass Merchant Server SDK (como alternativa, você pode integrar diretamente com nossas APIs do comerciante Masterpass).
- Relate a transação chamando o serviço de postback usando o Masterpass Merchant Server SDK (como alternativa, você pode se integrar diretamente com nossas APIs do Masterpass Merchant).


### Expresso Checkout


Com checkout expresso, a nossa experiência mais rápida, os consumidores podem consentir em compartilhar seus detalhes de pagamento com você durante um checkout padrão, permitindo-lhes completar checkouts futuro diretamente em seu site sem entrar em Masterpass.



**Nota: o checkout expresso não é suportado nos EUA e no Canadá. Por favor contacte o seu representante regional para mais informações.**



![[Image: Express Checkout Experience]](/media/84/b3/7f4785bf4ad1a35f7cb591532d38/7-express-checkout-experience-wireframe.png)


#### Opções de implementação


Express Checkout está atualmente disponível para os comerciantes que iniciar checkout em seu site e atender aos requisitos de segurança da MasterCard.



Se você está interessado em oferecer checkout expresso para seus consumidores, rever os nossos requisitos de segurança e instruções para começar.



Para fazer um checkout expresso, você deve implementar as seguintes etapas para obter seus consumidores emparelhados durante um checkout padrão e, em seguida, recuperar seus dados de pagamento durante as transações subseqüentes:



**Setup (obter o consentimento de emparelhamento do consumidor)**


1. Implemente o [checkout padrão](https://developer.mastercard.com/documentation/masterpass-merchant-integration-v7#standard-checkout).
2. Inicie o Masterpass interface do usuário para obter o consentimento de emparelhamento do consumidor durante um check-out padrão ou fora do checkout.
3. Extraia o valor **pairing\_verifier** da URL de retorno de chamada e use esse valor para solicitar um **pairingId** de Masterpass. Armazene este pairingId com o perfil do consumidor. (pairingId são de uso único ou seja, eles só podem ser usados para uma Masterpass API/SDK pedido
4. Siga o fluxo de checkout padrão.



**Nota**: pairingIds são de uso único; Eles só podem ser usados para um único Masterpass API/SDK solicitação.



**Pagamentos subsequentes**


1. Inicie um check-out do seu site e recupere o cartão de pagamento/s (últimos 4 dígitos somente) e os endereços de envio (onde relevante) usando uma solicitação de precheckout. Um Nova pairingId é retornada; Use esse ID para a próxima solicitação expresscheckout para esse consumidor.
2. Exibir o cartão do consumidor/s e o endereço de remessa/es (se relevante).Complete uma solicitação expresscheckout usando o cartão selecionado e o endereço de remessa (se relevante) para retornar os dados de pagamento PCI (conta Pan) para o cartão selecionado. Um Nova pairingId é retornada; Use essa ID para a próxima solicitação de precheckout para esse consumidor.
3. Autorizar o pagamento através do seu PSP ou adquirente usando os dados retornados na etapa 3
4. Faça uma solicitação de postback para registrar o resultado da autorização da etapa anterior.
5. Exibir uma tela de sucesso de pagamento com detalhes do pedido.





**Nota**: no checkout, o comerciante pode exibir a lista de cartões completos (para permitir que o consumidorpara selecionar qual usar) ou apenas o cartão padrão. Se exibir apenas o cartão padrão, o comerciante deve permitir que o consumidor para mudar para outro cartão para checkout. Consulte as[ diretrizes de marca para checkouts Express](/page/masterpass-branding-requirements#express-checkout) para obter mais detalhes.





O diagrama de seqüência a seguir detalha a API flui para configurar o check-out expresso de emparelhamento durante um checkout padrão:



![](https://developer.mastercard.com/media/d8/02/88dfbd0c4f16981073ecdfc8ea8d/setuppciexpresscheckoutpayment.png)



O diagrama de sequência a seguir detalha a API flui para configurar o check-out expresso emparelhamento durante os pagamentos subseqüentes:



![](https://developer.mastercard.com/media/1f/10/e32dec3a4e428986cfc016486f91/secondpciexpresscheckoutpayment.png)



O diagrama de seqüência a seguir detalha a API flui para setup Express Checkout emparelhamento fora checkout:



![](https://developer.mastercard.com/media/75/92/16c7c98f42b292d9881f67516843/pciexpresscheckoutparingoutside.png)


## Integração Web

* * *

### Biblioteca js


Adicione a biblioteca JavaScript Masterpass a sua página da Web:



Html


- Html



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<!-- Sandbox -->
<script type="text/javascript" src="https://sandbox.masterpass.com/integration/merchant.js"></script>

<!-- Production -->
<script type="text/javascript" src="https://masterpass.com/integration/merchant.js"></script>

```

### Botão Masterpass


Insira a URL do botão Masterpass na sua página de checkout (consulte a página [Masterpass digital activos](https://developer.mastercard.com/page/masterpass-digital-assets#masterpass-button) para todos os URLs aprovados de botão e aceitação da marca)



Html


- Html



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<img src="https://masterpass.com/dyn/img/btn/global/mp_chk_btn_147x034px.svg"/>

```


> Nota: o botão Masterpass exibido para seus consumidores depende de sua atividade prévia conosco. Para garantir a melhor experiência do consumidor, você deve usar as URLs fornecidas e não deve hospedar localmente o botão em seu site.


### Checkout padrão


**Chamar o Masterpass UI**



Chame a função checkout Masterpass da página de checkout do aplicativo quando o consumidor clica no botão Masterpass.



Javascript


- Javascript



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
// Invoke below javascript method
 
masterpass.checkout({
        "checkoutId": "c26966b0eae94a3fbe47f994b94394b2",                                   // Merchant checkout identifier received when merchant onboarded for masterpass
        "allowedCardTypes": ["master,amex,diners,discover,jcb,maestro,visa"],               // Card types accepted by merchant
        "amount": "789.53",                                                                 // Shopping cart subtotal
        "currency": "USD",                                                                  // Currency code for cart
        "shippingLocationProfile": "US,AU,BE",                                              // Shipping locations supported by merchant - configured in merchant portal
        "suppress3Ds": false,                                                               
```
Não é obrigatório para o país spcecific "suppressShippingAddress": false,//Set true quando itens carrinho tem bens digitais apenas "cartid": "1efed583-1824-436A-869f-286ebdb22ae2",                                   Identificador exclusivo para cart gerado pelo comerciante "callbackUrl": "< comerciante callback URL >"//o URL ao qual o navegador deve redirecionar quando checkout estiver concluído));

| Parâmetro |  Tipo de dados |  Obrigatório |  Descrição | |  checkoutid |  String |  Sim |



Exclusivo 32-caractere alfanumérico identificador gerado por Masterpass, que identifica suas configurações durante um checkout; Você pode encontrar esse valor na sua conta de desenvolvedores MasterCard.



Exemplo: 003901a19ce64f86992d1c0d3eeda26d



||  allowedCardTypes |  String array |  Sim |



Lista de marcas de cartão de pagamento suportadas por você; lista padrão de marcas de cartão de pagamento pode ser configurado no portal mercante e substituído em tempo de execução



Exemplo: ["Master, Amex, Diners, Discover, JCB, maestro, visa"]



||  montante |  String |  Sim | Valor da transação como um exemplo decimal: 100,50 ($100.50) | |  moeda |  String |  Sim |



Código ISO-4217 para a moeda da transação



Exemplo: USD



||  shippingLocationProfile |  String |  No |



Envio de perfis de localização suportados por você e criado no portal mercante



Exemplo: "nós, au, be"



||  suppress3Ds |  Boolean |  No | Defina como "true" para ignorar a autenticação do 3ds por Masterpass Wallet; default é false | |  suppressShippingAddress |  Boolean | No |  Defina como "true" se você não precisar de endereço de envio para checkout; default é false | |  cartid |  String |  Sim | Carro comerciante identificador | |  callbackUrl |  String |  No | Este parâmetro opcional pode ser usado para substituir o callbackUrl especificado no portal mercante. Observe que o valor callbackUrl especificado deve corresponder ao mesmo domínio de nível superior (conforme identificado pela biblioteca de domínio do Google) como o callbackUrl configurado no portal mercante. |



**Configurações de segurança adicionais**



Se você estiver usando DSRP ou DTVC, os parâmetros de invocação adicionais podem ser relevantes-para obter detalhes, consulte a seção Configurações de invocação da [interface do usuário Masterpass](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization#masterpass-dsrp-and-dynamic-token-verification-code-masterpass-ui-invocation-settings) do guia [Masterpass DSRP e token](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization) ing.



**CallbackURL substituir**Há uma opção para substituir o callbackURL para uma determinada transação para um diferente fornecido o domínio de nível superior da substituição corresponde ao domínio de nível superior do callbackURL no perfil comerciante no portal mercante. Domínio de nível superior deve ser um domínio público válido.



Por exemplo, se callbackURL configurado no portal do comerciante for [http://Simplify.com/callback](http://simplify.com/callback) , a URL de substituição pode ser:



*· Avanti.Simplify.com* *· Simplify.com:8080/TX/189?q=44*



**Testes de integração local**Se o teste de integração em sandbox requer redirecionar para localhost, em seguida, ele pode ser feito por mapeamento redirecionar domínio de nível superior no arquivo **host** s.Por exemplo, se callbackURL configurado no portal do comerciante for [http://Simplify.com/callback](http://simplify.com/callback) , o seguinte mapeamento deve ser adicionado ao arquivo hosts:



*Simplify.com 127.0.0.1*



Também é possível definir localhost como um callbackURL no portal mercante.


### Expresso Checkout


Masterpass suporta dois fluxos de emparelhamento: emparelhamento durante o checkout e emparelhamento fora do checkout.



**Emparelhamento fora do checkout**



Você pode permitir que os consumidores forneçam o consentimento de emparelhamento fora do checkout chamando a função pair da biblioteca Masterpass js quando o consumidor clica no botão Masterpass depois de fazer logon no seu site.



Javascript


- Javascript



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia





![](https://developer.mastercard.com/img/codebox/icon- src=) tela cheia




```
masterpass.pair({
"checkoutId":"c26966b0eae94a3fbe47f994b94394b2",   // This is a unique, 32-character alphanumeric identifier generated by Masterpass, which identifies your settings during a checkout.  You can find this value in your Mastercard Developers account.
"userId": "mpassUserId"                            // The unique consumer user identifier from the Merchant site.
});

```


|  Parâmetro |  Tipo de dados |  Obrigatório |  Descrição | |  checkoutid |  String |  Sim |



Exclusivo 32-caractere alfanumérico identificador gerado por Masterpass, que identifica suas configurações durante um checkout; Você pode encontrar esse valor na sua conta de desenvolvedores MasterCard



Exemplo: 003901a19ce64f86992d1c0d3eeda26d



||  userId |  String |  Sim | Identificador de usuário exclusivo do consumidor do site comerciante |



**Emparelhamento durante o checkout**



Você pode permitir que os consumidores forneçam o consentimento de emparelhamento durante o checkout padrão definindo requestPairing = true ao chamar a função checkout Masterpass da página de checkout do aplicativo quando o consumidor clica no botão Masterpass.



Javascript


- Javascript



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
masterpass.checkout({
  "checkoutId":"c26966b0eae94a3fbe47f994b94394b2",                          // This is a unique, 32-character alphanumeric identifier generated by Masterpass, which identifies your settings during a checkout.  You can find this value in your Mastercard Developers account
  "cartId":"1efed583-1824-436a-869f-286ebdb22ae2",                          // This is a merchant Cart identifier
  "allowedCardTypes": ["master,amex,diners,discover,jcb,maestro,visa"],     // Card brands accepted by merchant
  "amount": "789.53",                                                       // Shopping cart subtotal amount
  "currency": "USD",                                                        // The ISO-4217 code for currency of the transaction
  "suppress3Ds": false,                                                       // Set true to skip 3DS step
  "suppressShippingAddress": false,                                           // Set true when cart contains digital goods only
  "requestPairing": true,                                                 // Set true to request pairing consent from consumer
  "userId": "Test",                                                         // The unique consumer user identifier from the Merchant site
  "shippingLocationProfile":"US,AU,BE",                                     // Shipping locations supported by merchant - configured in merchant portal
});

```

### URL de retorno de chamada


URL de retorno de chamada é chamado quando o usuário conclui ou cancela a seleção de detalhes de pagamento ou ou fornecendo o consentimento de emparelhamento.



Exemplo de URL de retorno de chamada:



https://mymerchant.com/teststorefront/?oauth\_token=a561da1c18a89c53a4f9875f9d43fc46cd9bf3e1&**oauth\_verifier**= a561da1c18a89c53a4f9875f9d43fc46cd9bf3e1 & checkoutid = 7906244152148449430 & checkout\_resource\_url = https% 3 a% 2 f% 2 f sandbox. API. MasterCard. com% 2Fmasterpass% 2Fpaymentdata% 2Fa561da1c18a89c53a4f9875f9d43fc46cd9bf3e1 &**mpstatus**= sucesso



**oauth\_verifier-** identifica a transação. Usado para recuperar detalhes de pagamento do Masterpass Server **mpstatus-**retorna o status da interação do consumidor com a interface do usuário Masterpass. *sucesso* -consumidor completou com sucesso a seleção de detalhes do pagamento ou fornecendo o consentimento do emparelhamento. *Cancel* -o consumidor fechou a interface do usuário Masterpass sem selecionar dados de pagamento ou fornecer o consentimento de emparelhamento.


## Integração móvel

* * *


Para aplicações móveis MasterCard fornece suporte para o desenvolvimento de aplicativos nativos e Android, e também suporte para desenvolvedores que preferem trabalhar plataforma cruzada usando a estrutura Cordova/PhoneGap através do seguinte:


- Masterpass Merchant Ios SDK-este SDK fornece um wrapper em torno da API mercante que você pode usar para o desenvolvimento de aplicativos nativos Ios- [Masterpass Merchant Android SDK](/page/masterpass-merchant-mobile-checkout-sdk-for-android-v2) -este SDK fornece um wrapper em torno da API mercante que você pode usar para o desenvolvimento de aplicativos nativos Android
- [Masterpass Merchant SDK Cordova plugin](/page/masterpass-merchant-cordova-sdk-plug-in-for-ios-and-android) -suporte para o Cordova/PhoneGap Framework, permitindo que você escreva aplicativos Ios e Android usando JavaScript
    Você pode optar por usar um desses SDKs, ou, claro, você pode usar a API da Web a partir do seu código móvel, se preferir.  **Nota:** Masterpass não oferece suporte a WebView para implementação em-App devido a preocupações de segurança. Você deve usar o controlador de exibição Safari para as guias personalizadas Ios e Chrome para implementações do Android.


## Integração de backend

* * *

### SDKs do servidor
    Para a implementação mais simples do Masterpass Merchant APIs, recomendamos usar o nosso [Masterpass Merchant Server SDKs](https://developer.mastercard.com/page/masterpass-sdk-details-v2) na sua linguagem de programação preferida:

    [Java](https://developer.mastercard.com/page/masterpass-sdk-details-v2#java) [C#](https://developer.mastercard.com/page/masterpass-sdk-details-v2#c) [Ruby](https://developer.mastercard.com/page/masterpass-sdk-details-v2#ruby) [Php](https://developer.mastercard.com/page/masterpass-sdk-details-v2#php)

    Os links do SDK acima explicam como obter e configurar os SDKs. Para obter detalhes sobre como usar os SDKs para integrar o Masterpass, leia as seções a seguir que incluem detalhes de como fazer as chamadas de serviço necessárias em cada idioma/SDK.

    Se você deseja usar diretamente as APIs de RPC JSON, você pode consultar a nossa [documentação de referência de API](https://developer.mastercard.com/swagger/masterpasscheckoutv7) para obter detalhes completos.\* \* Observação: \* \* todos os pontos de extremidade RPC usam [autenticação OAuth1](/support-article/what-authentication-requirements-are-there-to-use-the-raw-rest-protocol).


### Checkout padrão
    Use o serviço **paymentData** para solicitar o cartão de pagamento do consumidor, o envio e a informação do destinatário durante um checkout.

    Observação também temos um paymentData criptografado para receber os mesmos dados usando o padrão de criptografia Web JSON.


##### Para os comerciantes compatíveis com PCI DSS
    Chame o serviço **paymentdata** para recuperar as informações de pagamento e envio do consumidor de Masterpass (para descrições e exemplos de parâmetros, consulte referência do SDK).

    Java


  - Java
  - C#
  - Ruby
  - Php

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
QueryParams queryParams = new QueryParams()
                .add("checkoutId", <checkoutIdValue>)
                .add("cartId", <cartIdValue>);
 
PaymentData paymentData = PaymentDataApi.show(<transactionIdValue>, queryParams);

```


> **Nota:** Em ordem para chamar **paymentdata,** você precisará de um identificador de transação válido (TransactionId) para cada transação. O identificador de transação é o oauth\_verifier valor enviado por Masterpass na URL de retorno de chamada após o Masterpass interface do usuário é fechado.

    O exemplo a seguir mostra a resposta esperada (para descrições de atributo de resposta e exemplos, consulte a referência do SDK).

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{
  "card" : {
    "brandId" : "master",
    "brandName" : "MasterCard",
    "accountNumber" : "1111111111111111",
    "cardHolderName" : "Ja
```
mes Stone "," expiryMonth ": 11," expiryYear ": 2021," billingAddress ": {" cidade ":" New York "," país ":" US "," subdivisão ":" US-NY "," linha1 ":" 123 Main St "," CEP ":" 10011 "}}," shippingAddress ": {" cidade ":  "Nova Iorque", "país": "nós", "subdivisão": "US-NY", "linha1": "123 Main St", "CEP": "10011"}, "personalInfo": {"destinatário": "James Stone", "recipientPhone": "9171234345", "recipientEmailAddress": "James.Stone@myemail.com"   }, "walletid": "101", "authenticationoptions": {"authenticateMethod": "3ds", "cardEnrollmentMethod": "manual", "eciFlag": "01", "paResStatus": "A", "scEnrollmentStatus": "y", "signatureVerification": "y", "XID": "STdPVjNmZDNwV0ltR 3NhZFpwRTA = "}}
##### Para comerciantes não compatíveis com PCI DSS
    Como um comerciante não compatível com PCI DSS, chamar o serviço **paymentdata** irá recuperar as informações de envio do consumidor e TransactionId de Masterpass.

    O exemplo a seguir mostra a resposta esperada (para descrições de atributo de resposta e exemplos, consulte a referência do SDK).

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{  
   "card":{  
      "brandId":"master",
      "brandName":"MasterCard",
      "accountNumber":"0022"
   },
   "shippingAddress":{  
      "city":"London",
      "country":"GB",
      "subdivision":"GB-London",
      "line1":"123 Main St",
      "postalCode":"10011"
   },
   "personalInfo":{  
      "recipientName":"James Stone",
      "recipientPhone":"9171234345",
      "recipientEmailAddress":"james.stone@myemail.com"
   },
   "walletId":"101",
   "authenticationOptions":{  
      "authenticateMethod":"NO AUTHENTICATION"
   }
}

```
    Use os seguintes pontos de extremidade para sandbox e API de produção:



> **Sandbox:** https://sandbox.API.MasterCard.com/Masterpass/paymentdata/*{Transaction*ID}



> **Produção:** https://API.MasterCard.com/Masterpass/paymentdata/*{Transaction*ID}


##### Dados de pagamento criptografados
    O ponto de extremidade de dados de pagamento criptografado pode ser usado para obter uma versão criptografada das informações recebidas por meio do ponto de extremidade paymentdata padrão. A URL do ponto de extremidade é/Masterpass/Encrypted-paymentdata/{transactionId}. Os dados de pagamento são criptografados usando o mecanismo padrão de criptografia JWE. Você pode ler mais sobre os padrões de criptografia JWE aqui: [https://Tools.ietf.org/html/draft-ietf-jose-JSON-Web-Encryption-40](https://tools.ietf.org/html/draft-ietf-jose-json-web-encryption-40)

    As seções a seguir são de relevância específica:

    O parâmetro ' ENC '-A128CBC-HS256 https://Tools.ietf.org/html/draft-ietf-jose-JSON-Web-Algorithms-40#section-5.1 o parâmetro ' alg '-RSA-OAEP https://Tools.ietf.org/html/draft-ietf-jose-JSON-Web-Algorithms-40#section-4.1

    **Exemplo de resposta de dados de pagamento criptografado**

    

{"encryptedPaymentData": "eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlNBLU9BRVAifQ. fWOubNQaP\_-W41kGBdvchxw9zIJDZmt06SlN2VaLhgpFD7YChEh5U3-INInebUyg5L60YUwJVL80saNZL3t8HyXgcH2Y2v4\_ 2qus6vejFsEo5fWg3cgfLB5b8pMygVdzeN7J7iPBmULlHirex25a7Bh256qqWaRBmZImABEBRcGfVKOs7OQuUX4NP8dI7FZdDnCh7sIjA5y0svcz4K1DzOCIgDuU5J1muw6QTAyX946wGL1pRFOEENXI8vYmeAtCmV83HR7psCNkzN2Evup69yXrtRgzuUzKUucAjOn3QoLyMx4PB7cIJBztRMnYj2IXZhBU23wxQkuhJS2WPh\_oKA. LEKYrRhmSDw\_s5vfjggCQQ. NdK9eEF26HLua8HgHjnkGYRQr\_ kgu3emGHNfe128qqgZbIVQLUjqbsPStHVhgHKzlKSEQEgI40Trz1jtSER9MwK3l1Z3hkwRB7coaRm65DnjpDJaldfyBCc9tIPE8rhoMe\_dWN0QMd9QKeB21TbbopeCDDADJtqK8J59OWQ43gJMV2jrJpCme9rUdlrxSBy7PC38gpF6jbqnfEfKdipC\_ncowNm9YUyjNHtI\_ a5mhvEK2DhqMXnVOlefJQoRKorihY0TxV5HcocX41sLtRkgUCnniMfZkRiwgQA0SumO0Nm-DAdhJTpAMyT4acyTk7J283avGKoZNtqkJlJlshBjuecQY6ivAru85wsAxZ0D8iHsSGtqJeiRCkvjvxe9f5fL1kxRnVDqU4iBTN\_ uJCw4kuWSkdf0PeYBMnFO5KqxT9eCCp8CnGwSg2GZLiPeW3bToMglP5h0NzBJRhJzqyjpSPiIy09cvGKmlh-YB3Lp3BpadK4aanLE2yDt7pmeRJEIWF1Oj6l7LM-dlUq1YRxxQdmBtf7BG6RL\_XJMju1JhH3n-4GP9bT1LvdUGVegtjDTCGY\_LTTfNlaAMpwlIuTuz6o\_208bf7\_ OuB4uFp82LHW6uWwyZZuWc1SP303nZFDAheSiNfW-ur4j1x0XQZsAGUuFxfrXScqT5gvArzZzOpg. TYJ-qGmo-zE5r\_agPvFPwg "}    

    Você precisará descriptografar o conteúdo do campo encryptedPaymentData acima usando sua chave particular obtida do arquivo de certificado. p12 usado com o SDK ou para fazer solicitações de oauth1 de RPC API JSON. O Masterpass SDK inclui uma biblioteca util JWE que pode ser usada para realizar a descriptografia.


### Expresso Checkout

##### Obter um ID de emparelhamento
    Uma vez que os consumidores assinaram em sua conta em seu site de eCommerce e desde que você concorde em emparelhar sua carteira Masterpass com você, recupere o valor **pairing\_verifier** do URL de retorno de chamada. Chame o serviço **pairingid** com esse valor como o pairingTransactionId para recuperar um novo pairingid de Masterpass.

    **Parâmetros de seqüência de caracteres de consulta Express callback**

    oauth\_token = bdca06c0e9013fdc277a513c15de13772c0e2547 & oauth\_verifier = bdca06c0e9013fdc277a513c15de13772c0e2547 & checkoutid = 8016026951850986635 & checkout\_resource\_url = https% 3A% 2F%[2Fsandbox.API.MasterCard.com](http://2fsandbox.api.mastercard.com/)% 2Fmasterpass% 2Fpaymentdata% 2Fbdca06c0e9013fdc277a513c15de13772c0e2547 &**pairing\_verifier = 2e74e13427dd82ab330142ec5ca27fee08ac721c**& pairing\_token = 2e74e13427dd82ab330142ec5ca27fee08ac721c & mpstatus = sucesso

    Java


  - Java
  - C#
  - Ruby
  - Php

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
QueryParams queryParams = new QueryParams()
                .add("pairingTransactionId", <pairingTransactionIdValue>)
                .add("userId", <userIdValue>);
 
Pairing pairingToken = PairingIdApi.show(queryParams);

```


> **Nota:** : a fim de fazer uma solicitação **pairingid** , você precisará de um valor pairingTransactionId válido. O pairingTransactionId é o pairing\_verifier valor enviado por Masterpass na URL de retorno de chamada após o Masterpass interface do usuário é fechado "

    O exemplo a seguir mostra a resposta esperada.

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{
  "pairingId" : "03787bf8cd09e22c3185423a6998abd27069a881"
}

```

##### Obter dados de precheckout
    Use o serviço **precheckoutdata** para solicitar dados de um consumidor previamente emparelhado (alias de cartão, envio de address\es (onde relevante) e informações de contato). A carteira irá enviar os últimos quatro dígitos do FPAN para ser exibido no alias do cartão de pagamento para cada cartão na carteira. O consumidor usará essas informações para selecionar um cartão de pagamento e endereço de remessa em seu site ou aplicativo antes de você iniciar um check-out expresso.

    O serviço **precheckoutdata** também retorna um novo pairingId. Este pairingId deve ser usado para a próxima chamada de serviço **precheckoutdata** / **expresscheckout** para este consumidor (normalmente, este último). PairingIds são de uso único.



> **Nota:** os dados de precheckout devem ser chamados para cada transação. Você

**não** deve armazenar os últimos detalhes do cartão usado do consumidor para uso futuro.    

    Java


  - Java
  - C#
  - Ruby
  - Php

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
PreCheckoutData precheckoutData = PreCheckoutDataApi.show(<pairingTokenIdValue>);

```
    O exemplo a seguir mostra a resposta esperada.

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{
  "cards" : [ {
    "brandName" : "MasterCard",
    "cardHolderName" : "James Stone",
    "cardId" : "6243e3bf-ea2a-4cbc-bec7-323684d5ee38",
    "expiryYear" : 2021,
    "expiryMonth" : 11,
    "lastFour" : "0014"
  }, {
    "brandName" : "Visa",
    "cardHolderName" : "James Stone",
    "cardId" : "2f6074b8-7f1e-4ac0-a1d0-f4679cac7f79",
    "expiryYear" : 2023,
    "expiryMonth" : 12,
    "lastFour" : "1111"
  } ],
  "shippingAddresses" : [ {
    "recipientInfo" : {
      "recipientName" : "James Stone",
      "recipientPhone" : "9171234567"
    },
    "addressId" : "45910e9f-4887-48fc-9a79-0b39428e89e0",
    "city" : "New York",
    "country" : "US",
    "subdivision" : "US-NY",
    "line1" : "123 Main St",
    "postalCode" : "10011"
  }, {
    "recipientInfo" : {
      "recipientName" : "James Stone",
      "recipientPhone" : "9171234567"
    },
    "addressId" : "122fcc06-4b1d-4520-b191-e9f8577b1a8a",
    "city" : "Boston",
    "country" : "US",
    "subdivision" : "US-MA",
    "line1" : "323 Grand Ave",
    "postalCode" : "02125"
  } ],
  "contactInfo" : {
    "firstName" : "James",
    "lastName" : "Stone",
    "country" : "US",
    "emailAddress" : "james.stome@myemail.com",
    "phoneNumber" : "9171234567"
  },
  "preCheckoutTransactionId" : "dcdb243d-fbae-47fe-b59b-705e94242d2f",
  "consumerWalletId" : "30729ad10cf32ccde82e61938d79b195",
  "walletName" : "masterpass",
  "pairingId" : "be90edd54aaf343770e790679a23d66e8a615503"
}

```
    Use os seguintes pontos de extremidade para sandbox e API de produção. (para descrições de parâmetro e exemplos, consulte SDK Reference.)



> **Sandbox:** https://sandbox.API.MasterCard.com/Masterpass/precheckoutdata/{pairingId}



> **Produção:** https://API.MasterCard.com/Masterpass/precheckoutdata/{pairingId}


##### Pedido expresso Checkout
    **Para os comerciantes compatíveis com PCI DSS**

    Depois de usar a API **precheckoutdata** e receber as informações de pagamento dos consumidores, use **expresscheckout** para concluir o checkout com as seleções do consumidor e recuperar seu cartão de pagamento completo, endereço de remessa e informações pessoais do destinatário de Masterpass.

    Java


  - Java
  - C#
  - Ruby
  - Php

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
E
```
xpressCheckoutRequest expressCheckoutRequest = New expressCheckoutRequest (). valor (< valorvalue >). CardId (< cardIdValue >). checkoutid (< checkoutIdValue >)                            . digitalGoods (false). Currency (< CurrencyValue >). pairingId (< pairinTokenIdValue >). preCheckoutTransactionId (< preCheckoutTransactionIdValue >)                            . shippingAddressId (< shippingAddressIdValue >);                             PaymentData PaymentData = ExpressCheckoutApi. Create (expressCheckoutRequest);    O exemplo a seguir mostra a resposta esperada.

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{
  "card" : {
    "brandId" : "master",
    "brandName" : "MasterCard",
    "accountNumber" : "************0014",
    "cardHolderName" : "James Stone",
    "expiryMonth" : 11,
    "expiryYear" : 2021,
    "billingAddress" : {
      "city" : "New York",
      "country" : "US",
      "subdivision" : "US-NY",
      "line1" : "123 Main St",
      "postalCode" : "10011"
    }
  },
  "shippingAddress" : {
    "city" : "New York",
    "country" : "US",
    "subdivision" : "US-NY",
    "line1" : "123 Main St",
    "postalCode" : "10011"
  },
  "personalInfo" : {
    "recipientName" : "James Stone",
    "recipientPhone" : "9171234567",
    "recipientEmailAddress" : "james.stone@myemail.com"
  },
  "walletId" : "101",
  "authenticationOptions" : {
    "authenticateMethod" : "NO AUTHENTICATION"
  },
  "pairingId" : "2a185727a8dd79a2ada8944cc19b0d38abcf2f57"
}

```
    **Para comerciantes não compatíveis com PCI DSS**

    Depois de usar a API **precheckoutdata** e receber as informações de pagamento dos consumidores, use o serviço **expresscheckout** para recuperar as informações de remessa do consumidor. O serviço **expresscheckout**retorna um novo pairingId. Armazene este pairingId com o perfil do consumidor para uso com a próxima chamada de serviço **precheckoutdata** para este consumo. PairingIds são de uso único.

    O exemplo a seguir mostra a resposta esperada.

    Json


  - Json

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
{
  "card" : {
    "accountNumber" : "0464"
  },
  "shippingAddress" : {
    "city" : "New York",
    "country" : "US",
    "subdivision" : "US-NY",
    "line1" : "123 Main St",
    "postalCode" : "10011"
  },
  "personalInfo" : {
    "recipientName" : "James Stone",
    "recipientPhone" : "9171234567",
    "recipientEmailAddress" : "james.stone@myemail.com"
  },
  "walletId" : "101",
  "authenticationOptions" : {
    "authenticateMethod" : "NO AUTHENTICATION"
  },
  "pairingId" : "feaea10701ca6ff11c4eb9960bf81e993ab85273"
}

```
    Use os seguintes pontos de extremidade para sandbox e API de produção (para descrições de parâmetro e exemplos, consulte referência do SDK).



> **Sandbox:** https://sandbox.API.MasterCard.com/Masterpass/expressc

heckout    



> **Produção:** https://API.MasterCard.com/Masterpass/expresscheckout

    Como um comerciante compatível com PCI DSS, depois de receber os detalhes de pagamento e envio do consumidor, você pode processar e, em seguida, relatar a transação chamando o serviço de **postback** .

    Como comerciante não compatível com PCI DSS, envie o Masterpass preCheckoutTransactionId recebido em precheckoutdata Response to PSP para recuperar dados compatíveis com PCI e transação de processo e, em seguida, relatar a transação, chamando o serviço de **postback**


### Processamento de transações
    Os comerciantes que manuseiam dados PCI devem usar os detalhes de pagamento do consumidor retornados de Masterpass, através da chamada **paymentdata** ou **expresscheckout** , para processar o pagamento usando o seu adquirente ou processador de pagamento.

    Comerciantes deescopo dados PCI deve consultar a documentação PSP Express Checkout para obter detalhes do fluxo de pagamento usando um PSP.


### Transações de relatórios
    Use o serviço **postback** após cada transação Masterpass para comunicar o resultado da transação.



> **Nota:** Com exceção de checkouts abandonados, todas as transações Masterpass devem ser relatadas por meio da API de **postback** .

    Java


  - Java
  - C#
  - Ruby
  - Php

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
ZonedDateTime zdt = LocalDateTime.now().atZone(ZoneId.systemDefault());
Date date = Date.from(zdt.toInstant());
 
Postback postback = new Postback()
                .transactionId(<transactionIdValue>)
                .currency(<currencyIdValue>)
                .paymentCode(<paymentCodeValue>)
                .paymentSuccessful(true)
                .amount(<amountValue>)
                .paymentDate(date)
 
PostbackApi.create(postback);

```
    O serviço de postback retorna o código de resposta http 204 para resposta bem-sucedida.

    Use os seguintes pontos de extremidade para sandbox e API de produção. (para descrições de parâmetro e exemplos, consulte SDK Reference.)



> **Sandbox:** https://sandbox.API.MasterCard.com/Masterpass/postback



> **Produção:** https://API.MasterCard.com/Masterpass/postback


## Referência do SDK

* * *

### PaymentDataApi
    programa

    Use este serviço para recuperar o cartão de pagamento do consumidor e os detalhes de envio do Masterpass. Os comerciantes novos ou existentes do Brasil que procuram o número da casa e o nome da rua como campos separados devem leverage estes dois pontos adicionais da extensão em sua integração do checkout de Masterpass. Linha 4 irá fornecer o número da casa e linha 5 irá fornecer o nome da rua. Os comerciantes brasileiros devem primeiro procurar dados nas linhas 4 e 5, e no caso em que não há dados encontrados lá, os comerciantes devem então procurar dados na linha 1. Método de solicitação: Get. URL da API:/Masterpass/paymentdata/{transactionId}

    Solicitação

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||transactionIdREQUIRED

    Identifica a transação para o qual deseja retornar dados de pagamento do consumidor. Este é o valor oauth\_verifier enviado por Masterpass na URL de retorno de chamada após o Masterpass interface do usuário é fechado.| String |  ||checkoutIdREQUIRED

    Este é um identificador alfanumérico exclusivo de 32 caracteres gerado por Masterpass, que identifica as configurações durante um check-out.  Você pode encontrar esse valor na sua conta de desenvolvedores MasterCard.| String |  ||cartIdREQUIRED

    Este é um identificador do carrinho do comerciante.| String |  ||pspId

    Este é o pspId passado pelo comerciante para selecionar o PSP para que os dados devem ser empurrados. O valor deste parâmetro é o valor ID na seção perfil comercial da conta do comerciante no portal Masterpass. Observação Este parâmetro só é usado para o modelo PSP Push.| String |  |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||Cartão

    

Os detalhes do cartão de pagamento.| ObJect | Ver atributos filho | |Card. brandIdREQUIRED    

    O cartão de identificação de marca referenciado por Masterpass (Master, Amex, Diners, Discover, JCB, maestro, visa).

    Exemplo: mestre | String | Mestre | |Card. brandNameREQUIRED

    O cartão de marca Full Name (MasterCard, American Express, Diners Club, Discover, JCB, maestro, visa).

    Exemplo: MasterCard | String | MasterCard | |Card. accountNumberREQUIRED

    O número do cartão, também conhecido como número de conta primária (Pan)

    Exemplo: 1111111111111111 | String | 1111111111111111 | |Card. cardHolderNameREQUIRED

    O nome do titular.

    Exemplo: James Stone | String | James Stone | |Card. CVC

    O código CVC ou DTVC do titular do cartão, se DTVC estiver habilitado. Consulte a documentação [DSRP e token](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization#dsrp-alternative-dynamic-token-verification) ing para obter mais detalhes.| String |  ||Card. expiryMonth

    O mês de expiração Pan, retornado como um número inteiro de um ou dois dígitos. Meses de dígito único não têm um zero à esquerda, por exemplo, abril = 4

    Exemplo: 11 | inteiro | 11 | |Card. expiryYear

    O ano de expiração Pan, retornado como um inteiro de quatro dígitos

    Exemplo: 2021 | inteiro | 2021 | |Card. billingAddressREQUIRED

    Retorna o endereço de faturamento associado ao cartão.| objeto | Ver atributos filho | |Card. billingAddress. cityREQUIRED

    A cidade do titular do cartão.

    Exemplo: Nova Iorque | String | Nova Iorque | |Card. billingAddress. countryREQUIRED

    País do titular do cartão, conforme definido pelos códigos de país ISO 3166-1 Alpha-2.

    Exemplo: EUA | String | EUA | |Card. billingAddress. subdivisões

    A subdivisão country's do titular do cartão, conforme definido pelo código ISO 3166-1 Alpha-2 para nós, CA, au, JP e br. Todos os outros países utilizam um campo de texto de forma livre.

    Exemplo: EUA-NY | String | EUA-NY | |Card. billingAddress. line1REQUIRED

    O número da casa do titular e o nome da rua.

    Exemplo: 123 Main St | String | 123 Main St | |Card. billingAddress. Linha2

    Número do apartamento do titular do cartão, número da suíte, etc.

    Exemplo: apt. 111 | String | apt. 111 | |Card. billingAddress. Line3

    As informações de endereço restantes do titular do cartão que não se encaixam nas linhas 1 e 2.

    Exemplo: Suite 12 | String | Suite 12 | |Card. billingAddress. Line4

    Isso só é devolvido para endereços no Brasil e fornece o número da casa de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: 111 | String | 111 | |Card. billingAddress. line5

    Isso só é devolvido para endereços no Brasil e fornece o nome da rua de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: Main St | String | Main St | |Card. billingAddress. CEP

    Código postal ou CEP do titular do cartão.

    Exemplo: 10011 | String | 10011 | |Card. lastFour

    Os últimos quatro dígitos da panela.

    Exemplo: 1111 | String | 1111 | |Card. cardatype

    o tipo de cartão (crédito/débito) usado no checkout. Disponível somente para transações de cartões de combinação brasileiras.

    Exemplo: crédito | String | Crédito | |shippingAddress

    Os detalhes do endereço de remessa.| objeto | Ver atributos filho | |shippingAddress do cityREQUIRED

    A cidade do titular do cartão.

    Exemplo: Nova Iorque | String | Nova Iorque | |shippingAddress do countryREQUIRED

    País do titular do cartão, conforme definido pelos códigos de país ISO 3166-1 Alpha-2.

    Exemplo: EUA | String | EUA | |shippingAddress. subdivisão

    A subdivisão country's do titular do cartão, conforme definido pelo código ISO 3166-1 Alpha-2 para nós, CA, au, JP e br. Todos os outros países utilizam um campo de texto de forma livre.

    Exemplo: EUA-NY | String | EUA-NY | |shippingAddress do line1REQUIRED

    O número da casa do titular e o nome da rua.

    Exemplo: 123 Main St | String | 123 Main St | |shippingAddress do Linha2

    Número do apartamento do titular do cartão, número da suíte, etc.

    Exemplo: apt. 111 | String | apt. 111 | |shippingAddress do Line3

    As informações de endereço restantes do titular do cartão que não se encaixam nas linhas 1 e 2.

    Exemplo: Suite 12 | String | Suite 12 | |shippingAddress do Line4

    Isso só é devolvido para endereços no Brasil e fornece o número da casa de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    

Exemplo: 111 | String | 111 | |shippingAddress do line5    

    Isso só é devolvido para endereços no Brasil e fornece o nome da rua de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: Main St | String | Main St | |shippingAddress. CEP

    Código postal ou CEP do titular do cartão.

    Exemplo: 10011 | String | 10011 | |personalInfo

    Informações pessoais do destinatário.| objeto | Ver atributos filho | |personalInfo. RECIPIENTNAME

    O nome do destinatário.

    Exemplo: James Stone | String | James Stone | |personalInfo do recipientPhone

    O número de telefone do destinatário.

    Exemplo: 9171234567 | String | 9171234567 | |personalInfo do recipientEmailAddress

    Endereço de e-mail do destinatário.

    Exemplo: James.Stone@gmail.com | String | James.Stone@gmail.com | |Token

    As informações de cartão tokened. A token de anotação não está disponível para o check-out expresso. Consulte a documentação [DSRP e token](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization) ing para obter mais detalhes.| objeto | Ver atributos filho | |tokening. fPanSuffix

    Os últimos dígitos do número do cartão. (FPAN) Normalmente o sufixo é os últimos quatro dígitos.

    Exemplo: 1111 | String | 1111 | |tokening. tokenRequestorId

    A ID do solicitante de token.

    Exemplo: 59812345678 | String | 59812345678 | |tokening. paymentAccountReference

    A referência da conta de pagamento.

    Exemplo: Q1Z28RKA1EBL470G9XAG00R5 | String | Q1Z28RKA1EBL470G9XAG00R5 | |tokening. criptograma

    O criptograma gerado pela carteira Masterpass do consumidor.| objeto | Ver atributos filho | |tokenização. criptograma. cryptovalue

    O criptograma gerado pela carteira Masterpass do consumidor

    Exemplo: Qwertyuio0987654321asdfghjklpois | String | Qwertyuio0987654321asdfghjklpois | |tokening. criptograma. cryptotype

    O tipo de criptograma gerado pelos consumidores Masterpass carteira. Masterpass passa a seleção mais segura (ICC) se o comerciante ou prestador de serviços indicou que pode aceitar ambos os tipos (UCAF, ICC).

    Exemplo: UCAF | String | UCAF | |tokening. criptograma. unpredictableNumber

    O Base64 codificado número imprevisível. EMV número aleatório de qualidade gerado pelo comerciante, provedor de serviços, ou, Masterpass (se NULL).

    Exemplo: 413142 | String | 413142 | |tokenização. criptograma. cse

    O valor do indicador de comércio electrónico (CSE) (de 48 se 42 posição 3). Presente somente quando o tipo de criptografia é UCAF. Para cartões de marca MasterCard, o valor é: 02 autenticado pelo ACS (responsabilidade do emissor do cartão)

    Exemplo: 2 | String | 2 | |carteiraid

    O identificador exclusivo para uma carteira que ajuda a identificar a carteira de origem para a transação.

    Exemplo: 101 | String | 101 | |carteiraname

    O nome da carteira.

    Exemplo: Masterpass | String | Masterpass | |authenticationoptions

    As informações de autenticação.| objeto | Ver atributos filho | |autenticaçãooptions. authenticateMethod

    O método usado para autenticar o titular do cartão no checkout. Os valores válidos são apenas comerciante, 3ds, sem autenticação, criptograma

    Exemplo: 3ds | String | 3ds | |autenticaçãooptions. cardEnrollmentMethod

    O método pelo qual o cartão foi adicionado à carteira. Os valores válidos são: manual Direct provisionado manual do 3ds e da NFC Tap.

    Exemplo: manual | String | MANUAL | |autenticaçãooptions. cAvv

    O valor de verificação de autenticação do titular do cartão (CAVV) gerado pelo emissor da placa após a autenticação bem-sucedida do titular. Isso deve ser passado na mensagem de autorização.

    Exemplo: NULL | String | NULL | |autenticaçãooptions. eciFlag

    A bandeira do código de comércio electrónico (CSE). Os valores possíveis são os seguintes: MasterCard: 00: no Authentication 01: tentativas (responsabilidade do emissor do cartão) 02: autenticado pelo ACS (cartão de responsabilidade emitente) 03: Maestro (MARP) 05: autenticação baseada em riscos (emissor, não em uso) 06: autenticação baseada em riscos (comerciante , não em uso) visa: 05: autenticado (responsabilidade emissor do cartão) 06: tentativas (responsabilidade emissor do cartão) 07: sem autenticação 3ds (comerciante passivo)

    Exemplo: 1 | String | 1 | |autenticaçãooptions. masterCardAssignedID

    O valor atribuído pela MasterCard e representa programas associados diretamente com placas maestro. Este campo deve ser fornecido no pedido de autorização do comerciante.

    

Exemplo: NULL | String | NULL | |authenticationoptions.paResStatus    

    A mensagem formatada, assinada digitalmente, e enviada a partir do ACS (emissor) para o MPI fornecendo os resultados do emissor MasterCard SecureCode/verificado pela autenticação titular do cartão Visa. Os valores possíveis são: Y-o cartão foi autenticado com êxito via 3-d Secure a-significa que ou (a) a transação foi autenticada com êxito através de uma transação de tentativas seguras 3-d ou (b) o titular do cartão foi solicitado a ativar 3-d seguro durante compras, mas declinou (visto). Os resultados da U-Authentication não estavam disponíveis.

    Exemplo: A | String | A | |autenticaçãooptions. scEnrollmentStatus

    O status de inscrição SecureCode Mastercard. Indica se o emissor do cartão suporta a autenticação do pagador para esta placa. Os valores possíveis são os seguintes: Y-o cartão é elegível para autenticação segura 3-D. N-o cartão não é elegível para autenticação segura 3-D. A pesquisa em U do status de elegibilidade segura do Card 3-D não estava disponível ou o cartão é inaplicável (por exemplo, cartões pré-pagos).

    Exemplo: Y | String | Y | |autenticaçãooptions. signatureVerification

    A verificação de assinatura. Os valores possíveis são os seguintes: Y-indica que a assinatura dos pares foi validada com êxito e o conteúdo da mensagem pode ser confiável. N-indica que para uma variedade de razões (adulteração, expiração do certificado e assim por diante) os pares não puderam ser validados e o resultado não deve ser confiável.

    Exemplo: Y | String | Y | |autenticaçãooptions. XID

    O identificador de transação resultante do processamento de autenticação.

    Exemplo: STdPVjNmZDNwV0ltR3NhZFpwRTA = | String | STdPVjNmZDNwV0ltR3NhZFpwRTA = | |authenticationoptions. SLI

    o indicador de nível de segurança resultante do processamento de autenticação para o código Secure MasterCard

    Exemplo: 222 | String | 222 | |autenticaçãooptions. AAV

    o valor de autenticação correntista resultante do processamento de autenticação para o código Secure MasterCard

    Exemplo: nlna3Zxb2hua2JhZXVqZmZ5bmE = | String | nlna3Zxb2hua2JhZXVqZmZ5bmE = | |autenticaçãooptions. cardVerificationStatus

    O status de verificação de cartão resultante do processamento de autenticação para o código Secure MasterCard. Os seguintes valores são possíveis:


  - Autenticação Y bem-sucedida
  - N-autenticação sem sucesso
  - U-não foi possível executar a autenticação
  - A-tentativas de processamento realizada
  - C-desafio exigido

    Exemplo: Y | String | Y | |pairingId

    O novo pairingId-somente retornado para uma solicitação de checkout expresso

    Exemplo: 03787bf8cd09e22c3185423a6998abd27069a881 | String | 03787bf8cd09e22c3185423a6998abd27069a881 | |pspTransactionId

    a ID de transação retornada pelo PSP. Este parâmetro só é devolvido no modelo PSP Push. Use este parâmetro ao fazer uma solicitação de pagamento usando o ponto de extremidade personalizado desde o seu PSP | String |  |


### EncryptedPaymentDataApi
    programa

    Use este serviço para recuperar o cartão de pagamento do consumidor criptografado e os detalhes de envio do Masterpass. URL da API:/Masterpass/Encrypted-paymentdata/{transactionId}

    Solicitação

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||transactionIdREQUIRED

    Identifica a transação para o qual deseja retornar dados de pagamento do consumidor. Este é o valor oauth\_verifier enviado por Masterpass na URL de retorno de chamada após o Masterpass interface do usuário é fechado.| String |  ||checkoutIdREQUIRED

    Este é um identificador alfanumérico exclusivo de 32 caracteres gerado por Masterpass, que identifica as configurações durante um check-out.  Você pode encontrar esse valor na sua conta de desenvolvedores MasterCard.| String |  ||cartIdREQUIRED

    Este é um identificador do carrinho do comerciante.| String |  |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||encryptedPaymentDataREQUIRED

    os detalhes de pagamento criptografados-consulte resposta paymentdata padrão para conteúdo unencrpyted. As informações de pagamento são criptografadas usando criptografia Web JSON.| String |  |


### PostbackApi
    Criar

    Esta é a etapa final na transação e relata o resultado de suas transações para Masterpass. Postback é necessário para todas as transações (transações abandonadas não precisam ser relatadas). O serviço de postback retorna o código de resposta http 204 para resposta bem-sucedida. Método request: post. URL da API:/Masterpass/postback

    

ReBusca    

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||transactionIdREQUIRED

    Identifica a transação para o qual deseja retornar dados de pagamento do consumidor. Para checkout padrão: TransactionId é o valor oauth\_verifier enviado por Masterpass na URL de retorno de chamada após a interface de usuário Masterpass é fechada. Para expresso Checkout: TransactionId é preCheckoutTransactionID usado para expresscheckout chamada.

    Exemplo: 3f1be85dbdc304da7b0cb3548e954b4cc3eb4d5f | String | 3f1be85dbdc304da7b0cb3548e954b4cc3eb4d5f | |currencyREQUIRED

    O código ISO-4217 para a moeda da transação.

    Exemplo: USD | String | USD | |amountREQUIRED

    O valor da transação como um decimal Value. Somente valores positivos são permitidos

    Exemplo: 10000,0 | número | 10000,0 | |paymentSuccessfulREQUIRED

    O indicador de status do pagamento do seu processador de pagamento (verdadeiro, falso).

    Exemplo: true | Boolean | true | |paymentCodeREQUIRED

    O código de aprovação de seis dígitos retornado pela API de pagamento. Note que se nenhum código de pagamento foi gerado-por exemplo, se o pagamento foi recusado-você deve passar o valor "UNAVLB" aqui. Também pode haver circunstâncias em que um pagamento foi bem-sucedido, mas nenhum código de pagamento está disponível, caso em que "UNAVLB" deve ser usado aqui.

    Exemplo: 684827 | String | 684827 | |paymentDateREQUIRED

    A data da compra.

    Exemplo: 1505831127478 | String | 1505831127478 | |preCheckoutTransactionId

    O preCheckoutTransactionId a partir do ExpressCheckout resposta.

    Exemplo: dcdb243d-fbae-47FE-b59b-705e94242d2f | String | dcdb243d-fbae-47FE-b59b-705e94242d2f |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- |


### PairingIdApi
    programa

    Use este serviço para obter o identificador de emparelhamento do consumidor de Masterpass quando optar por compartilhar as informações de pagamento e envio de sua carteira Masterpass para uso futuro em um check-out expresso. Método de solicitação: Get. URL da API:/Masterpass/pairingid

    Solicitação

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||pairingTransactionIdREQUIRED

    Passe o valor do parâmetro de seqüência de caracteres de consulta pairing\_verifier retornado na URL de retorno de chamada Masterpass.| String |  ||userIdREQUIRED

    O identificador de usuário exclusivo do consumidor do site mercante.| String |  |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||pairingIdREQUIRED

    O novo pairingId usado para buscar pre-checkout dados para este consumidor.

    Exemplo: 03787bf8cd09e22c3185423a6998abd27069a881 | String | 03787bf8cd09e22c3185423a6998abd27069a881 |


### PreCheckoutDataApi
    programa

    Use o pairingID do consumidor para recuperar suas informações de envio e pagamento antes de concluir um check-out expresso.  Você pode usar os dados retornados deste serviço para confirmar as seleções de pagamento do usuário antes de concluir o checkout. Método de solicitação: Get. URL da API:/Masterpass/precheckoutdata/{pairingId}

    Solicitação

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||pairingIdREQUIRED

    O pairingId original usado para buscar os dados do pre-checkout para a carteira de um consumidor emparelhado com um comerciante.| String |  |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||cartões []

    As cartas na carteira emparelhada.| array | Ver atributos filho | |cards []. marca

    O cartão de marca Full Name (MasterCard, American Express, Diners Club, Discover, JCB, maestro, visa).

    Exemplo: MasterCard | String | MasterCard | |cards []. titular do cartão

    O nome do titular para um cartão na carteira.

    Exemplo: James Stone | String | James Stone | |cards []. CardId

    O único indenifier para um cartão na carteira.

    Exemplo: 6243e3bf-ea2a-4cbc-bec7-323684d5ee38 | String | 6243e3bf-ea2a-4cbc-bec7-323684d5ee38 | |cards []. Default

    Valor booleano que identifica uma placa como o cartão padrão para a carteira (especificado pelo usuário).

    Exemplo: true | Boolean | true | |cards []. expiryYear

    O ano de expiração Pan, retornado como um inteiro de quatro dígitos

    Exemplo: 2021 | inteiro | 2021 | |cards []. expiryMonth

    

O mês de expiração Pan, retornado como um número inteiro de um ou dois dígitos. Único dígitomeses não têm um zero à esquerda, por exemplo, abril = 4    

    Exemplo: 11 | inteiro | 11 | |cards []. lastFour

    Os últimos quatro dígitos da panela.

    Exemplo: 1111 | String | 1111 | |shippingAddresses []

    os endereços de envio de detalhes.| array | Ver atributos filho | |shippingAddresses []. recipientInfo

    as informações do destinatário.| objeto | Ver atributos filho | |shippingAddresses []. recipientInfo. RECIPIENTNAME

    o nome do destinatário.

    Exemplo: James Stone | String | James Stone | |shippingAddresses []. recipientInfo. recipientPhone

    o telefone do destinatário.

    Exemplo: 9171234567 | String | 9171234567 | |shippingAddresses []. AddressID

    a identificação do endereço.

    Exemplo: 122fcc06-4b1d-4520-b191-e9f8577b1a8a | String | 122fcc06-4b1d-4520-b191-e9f8577b1a8a | |shippingAddresses []. Default

    a seleção padrão.

    Exemplo: true | Boolean | true | |shippingAddresses []. cidade

    a cidade do titular do cartão.

    Exemplo: Nova Iorque | String | Nova Iorque | |shippingAddresses []. Country

    o país do titular do cartão, tal como definido pelos códigos ISO 3166-1 alfa-2 dígitos; por exemplo, e.u. é os Estados Unidos, au é a Austrália, CA é o Canadá, GB é o Reino Unido, e assim por diante.

    Exemplo: EUA | String | EUA | |shippingAddresses []. subdivisão

    a subdivisão country's do titular do cartão, conforme definido pelo código de dígito ISO 3166-1 alfa-2; por exemplo, nós-VA é Virginia, nós-Oh é Ohio, e assim por diante.

    Exemplo: EUA-NY | String | EUA-NY | |shippingAddresses []. linha1

    o endereço na linha 1 é usado para o número de rua e o nome da rua.

    Exemplo: 123 Main St | String | 123 Main St | |shippingAddresses []. Linha2

    o endereço na linha 2 é usado para o número do apartamento, número da suíte, e assim por diante.

    Exemplo: apt. 12 | String | apt. 12 | |shippingAddresses []. Line3

    o endereço na linha 3 é usado para inserir as informações de endereço restantes se ela não se encaixar nas linhas 1 e 2.

    Exemplo: Suite 123 | String | Suite 123 | |shippingAddresses []. Line4

    o endereço na linha 4 é usado para inserir as informações de endereço restantes se ela não se encaixar nas linhas 1, 2 e 3.

    Exemplo: construindo 1s | String | construindo 1s | |shippingAddresses []. line5

    o endereço na linha 5 é usado para inserir as informações de endereço restantes se ela não se encaixar na linha 1, 2, 3 e 4.

    Exemplo: NULL | String | NULL | |shippingAddresses []. CEP

    o código postal ou CEP anexado ao endereço de endereçamento com a finalidade de classificar o correio.

    Exemplo: 10011 | String | 10011 | |contactInfo

    os detalhes da informação de contato.| objeto | Ver atributos filho | |contactInfo. FirstName

    O primeiro nome associado ao usuário da carteira.

    Exemplo: Tiago | String | James | |contactInfo. LastName

    O sobrenome associado ao usuário da carteira.

    Exemplo: Stone | String | Pedra | |contactInfo. Country

    O país associado com o usuário da carteira.

    Exemplo: EUA | String | EUA | |contactInfo. EmailAddress

    O endereço de e-mail associado com o usuário da carteira.

    Exemplo: James.Stone@myemail.com | String | James.Stone@myemail.com | |contactInfo. numero

    O número de telefone associado ao usuário da carteira.

    Exemplo: 9171234567 | String | 9171234567 | |preCheckoutTransactionId

    A ID de transação precheckout.

    Exemplo: dcdb243d-fbae-47FE-b59b-705e94242d2f | String | dcdb243d-fbae-47FE-b59b-705e94242d2f | |consumerWalletId

    Carteira de identidade do consumidor.

    Exemplo: 30729ad10cf32ccde82e61938d79b195 | String | 30729ad10cf32ccde82e61938d79b195 | |carteiraname

    O nome da carteira.

    Exemplo: Masterpass | String | Masterpass | |pairingId

    Um novo pairingId de uso único para a próxima solicitação de API para este consumidor

    Exemplo: be90edd54aaf343770e790679a23d66e8a615503 | String | be90edd54aaf343770e790679a23d66e8a615503 |


### ExpressCheckoutApi
    Criar

    Este serviço é usado para recuperar o cartão de pagamento completo do consumidor, endereço de remessa e informações pessoais do destinatário de Masterpass ao executar um checkout expresso. Se o comerciante for compatível com PCI, essa API retornará a carga completa.  Se o comerciante não for compatível com PCI, essa API retornará somente dados não-PCI. Em ambos os casos, um novo pairingId será devolvido ao comerciante. Método request: post. URL da API:/Masterpass/expresscheckout

    Solicitação

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||checkoutIdREQUIRED

    O identificador de checkout mercante.

    Exemplo: 003901a19ce64f86992d1c0d3eeda26d | String | 003901a19ce64f86992d1c0d3eeda26d | |pairingIdREQUIRED

    O pairingId único usado para buscar o cartão selecionado e os dados de endereço de uma carteira que é emparelhado com um comerciante durante o check-out expresso.

    Exemplo: 03787bf8cd09e22c3185423a6998abd27069a881 | String | 03787bf8cd09e22c3185423a6998abd27069a881 | |preCheckoutTransactionIdREQUIRED

    O identificador de precheckout da resposta PreCheckoutApi.

    Exemplo: dcdb243d-fbae-47FE-b59b-705e94242d2f | String | dcdb243d-fbae-47FE-b59b-705e94242d2f | |amountREQUIRED

    A quantidade de transação como valor decimal

    Exemplo: 1000,0 | número | 1000,0 | |currencyREQUIRED

    O código ISO-4217 para a moeda da transação.

    Exemplo: USD | String | USD | |cardIdREQUIRED

    O identificador de cartão de PreCheckoutApi resposta.

    Exemplo: 6243e3bf-ea2a-4cbc-bec7-323684d5ee38 | String | 6243e3bf-ea2a-4cbc-bec7-323684d5ee38 | |shippingAddressIdREQUIRED

    O shippingAddress identificador de PreCheckoutApi resposta.

    Exemplo: 45910e9f-4887-48FC-9a79-0b39428e89e0 | String | 45910e9f-4887-48FC-9a79-0b39428e89e0 | |digitalGoods

    O sinalizador para indicar bens digitais estão sendo comprados para que um endereço de remessa não é exigido para a transação.

    Exemplo: false | Boolean | false | |pspId

    Este é o pspId passado pelo comerciante para selecionar o PSP para empurrar dados de pagamento. O valor deste parâmetro é o valor ID na seção perfil comercial da conta do comerciante no portal Masterpass. Observação Este parâmetro só é usado para o modelo PSP Push.| String |  |


  - Falhou

    Ocultar resposta


* * *

```


```
    Referência de resposta

    | Parâmetro | Tipo | Exemplo | | --- | --- | --- ||Cartão

    Os detalhes do cartão de pagamento.| objeto | Ver atributos filho | |Card. brandIdREQUIRED

    O cartão de identificação de marca referenciado por Masterpass (Master, Amex, Diners, Discover, JCB, maestro, visa).

    Exemplo: mestre | String | Mestre | |Card. brandNameREQUIRED

    O cartão de marca Full Name (MasterCard, American Express, Diners Club, Discover, JCB, maestro, visa).

    Exemplo: MasterCard | String | MasterCard | |Card. accountNumberREQUIRED

    O número do cartão, também conhecido como número de conta primária (Pan)

    Exemplo: 1111111111111111 | String | 1111111111111111 | |Card. cardHolderNameREQUIRED

    O nome do titular.

    Exemplo: James Stone | String | James Stone | |Card. CVC

    O código CVC ou DTVC do titular do cartão, se DTVC estiver habilitado. Consulte a documentação [DSRP e token](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization#dsrp-alternative-dynamic-token-verification) ing para obter mais detalhes.| String |  ||Card. expiryMonth

    O mês de expiração Pan, retornado como um número inteiro de um ou dois dígitos. Meses de dígito único não têm um zero à esquerda, por exemplo, abril = 4

    Exemplo: 11 | inteiro | 11 | |Card. expiryYear

    O ano de expiração Pan, retornado como um inteiro de quatro dígitos

    Exemplo: 2021 | inteiro | 2021 | |Card. billingAddressREQUIRED

    Retorna o endereço de faturamento associado ao cartão.| objeto | Ver atributos filho | |Card. billingAddress. cityREQUIRED

    A cidade do titular do cartão.

    Exemplo: Nova Iorque | String | Nova Iorque | |Card. billingAddress. countryREQUIRED

    País do titular do cartão, conforme definido pelos códigos de país ISO 3166-1 Alpha-2.

    Exemplo: EUA | String | EUA | |Card. billingAddress. subdivisões

    A subdivisão country's do titular do cartão, conforme definido pelo código ISO 3166-1 Alpha-2 para nós, CA, au, JP e br. Todos os outros países utilizam um campo de texto de forma livre.

    Exemplo: EUA-NY | String | EUA-NY | |Card. billingAddress. line1REQUIRED

    O número da casa do titular e o nome da rua.

    Exemplo: 123 Main St | String | 123 Main St | |Card. billingAddress. Linha2

    Número do apartamento do titular do cartão, número da suíte, etc.

    Exemplo: apt. 111 | String | apt. 111 | |Card. billingAddress. Line3

    As informações de endereço restantes do titular do cartão que não se encaixam nas linhas 1 e 2.

    Exemplo: Suite 12 | String | Suite 12 | |Card. billingAddress. Line4

    Isso só é devolvido para endereços no Brasil e fornece o número da casa de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: 111 | String | 111 | |Card. billingAddress. line5

    Isso só é devolvido para endereços no Brasil e fornece o nome da rua de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: Main St | String | Main St | |Card. billingAddress. CEP

    Código postal ou CEP do titular do cartão.

    Exemplo: 10011 | String | 10011 | |Card. lastFour

    Os últimos quatro dígitos da panela.

    Exemplo: 1111 | String | 1111 | |Card. cardatype

    o tipo de cartão (crédito/débito) usado no checkout. Disponível somente para transações de cartões de combinação brasileiras.

    Exemplo: crédito | String | Crédito | |shippingAddress

    Os detalhes do endereço de remessa.| objeto | Ver atributos filho | |shippingAddress do cityREQUIRED

    A cidade do titular do cartão.

    Exemplo: Nova Iorque | String | Nova Iorque | |shippingAddress do countryREQUIRED

    País do titular do cartão, conforme definido pelos códigos de país ISO 3166-1 Alpha-2.

    Exemplo: EUA | String | EUA | |shippingAddress. subdivisão

    A subdivisão country's do titular do cartão, conforme definido pelo código ISO 3166-1 Alpha-2 para nós, CA, au, JP e br. Todos os outros países utilizam um campo de texto de forma livre.

    Exemplo: EUA-NY | String | EUA-NY | |shippingAddress do line1REQUIRED

    O número da casa do titular e o nome da rua.

    Exemplo: 123 Main St | String | 123 Main St | |shippingAddress do Linha2

    Número do apartamento do titular do cartão, número da suíte, etc.

    Exemplo: apt. 111 | String | apt. 111 | |shippingAddress do Line3

    As informações de endereço restantes do titular do cartão que não se encaixam nas linhas 1 e 2.

    Exemplo: Suite 12 | String | Suite 12 | |shippingAddress do Line4

    Isso só é devolvido para endereços no Brasil e fornece o número da casa de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: 111 | String | 111 | |shippingAddress do line5

    Isso só é devolvido para endereços no Brasil e fornece o nome da rua de faturamento do titular do cartão. Se nenhum dado for retornado para este campo, em seguida, cartão de referência. billingAddress. linha1

    Exemplo: Main St | String | Main St | |shippingAddress. CEP

    Código postal ou CEP do titular do cartão.

    Exemplo: 10011 | String | 10011 | |personalInfo

    Informações pessoais do destinatário.| objeto | Ver atributos filho | |personalInfo. RECIPIENTNAME

    O nome do destinatário.

    Exemplo: James Stone | String | James Stone | |personalInfo do recipientPhone

    O número de telefone do destinatário.

    Exemplo: 9171234567 | String | 9171234567 | |personalInfo do recipientEmailAddress

    Endereço de e-mail do destinatário.

    Exemplo: James.Stone@gmail.com | String | James.Stone@gmail.com | |Token

    As informações de cartão tokened. A token de anotação não está disponível para o check-out expresso. Consulte a documentação [DSRP e token](https://developer.mastercard.com/page/masterpass-dsrp-and-tokenization) ing para obter mais detalhes.| objeto | Ver atributos filho | |tokening. fPanSuffix

    Os últimos dígitos do número do cartão. (FPAN) Normalmente o sufixo é os últimos quatro dígitos.

    Exemplo: 1111 | String | 1111 | |tokening. tokenRequestorId

    A ID do solicitante de token.

    Exemplo: 59812345678 | String | 59812345678 | |tokening. paymentAccountReference

    A referência da conta de pagamento.

    Exemplo: Q1Z28RKA1EBL470G9XAG00R5 | String | Q1Z28RKA1EBL470G9XAG00R5 | |tokening. criptograma

    O criptograma gerado pela carteira Masterpass do consumidor.| objeto | Ver atributos filho | |tokenização. criptograma. cryptovalue

    O criptograma gerado pela carteira Masterpass do consumidor

    Exemplo: Qwertyuio0987654321asdfghjklpois | String | Qwertyuio0987654321asdfghjklpois | |tokening. criptograma. cryptotype

    O tipo de criptograma gerado pelos consumidores Masterpass carteira. Masterpass passa a seleção mais segura (ICC) se o comerciante ou prestador de serviços indicou que pode aceitar ambos os tipos (UCAF, ICC).

    Exemplo: UCAF | String | UCAF | |tokening. criptograma. unpredictableNumber

    O Base64 codificado número imprevisível. EMV número aleatório de qualidade gerado pelo comerciante, provedor de serviços, ou, Masterpass (se NULL).

    Exemplo: 413142 | String | 413142 | |tokenização. criptograma. cse

    

O valor do indicador de comércio electrónico (CSE) (de 48 se 42 posição 3). Presente somente quando o tipo de criptografia é UCAF. Para cartões de marca MasterCard, o valor é: 02 AuthenticatEd por ACS (cartão responsabilidade emitente)    

    Exemplo: 2 | String | 2 | |carteiraid

    O identificador exclusivo para uma carteira que ajuda a identificar a carteira de origem para a transação.

    Exemplo: 101 | String | 101 | |carteiraname

    O nome da carteira.

    Exemplo: Masterpass | String | Masterpass | |authenticationoptions

    As informações de autenticação.| objeto | Ver atributos filho | |autenticaçãooptions. authenticateMethod

    O método usado para autenticar o titular do cartão no checkout. Os valores válidos são apenas comerciante, 3ds, sem autenticação, criptograma

    Exemplo: 3ds | String | 3ds | |autenticaçãooptions. cardEnrollmentMethod

    O método pelo qual o cartão foi adicionado à carteira. Os valores válidos são: manual Direct provisionado manual do 3ds e da NFC Tap.

    Exemplo: manual | String | MANUAL | |autenticaçãooptions. cAvv

    O valor de verificação de autenticação do titular do cartão (CAVV) gerado pelo emissor da placa após a autenticação bem-sucedida do titular. Isso deve ser passado na mensagem de autorização.

    Exemplo: NULL | String | NULL | |autenticaçãooptions. eciFlag

    A bandeira do código de comércio electrónico (CSE). Os valores possíveis são os seguintes: MasterCard: 00: no Authentication 01: tentativas (responsabilidade do emissor do cartão) 02: autenticado pelo ACS (cartão de responsabilidade emitente) 03: Maestro (MARP) 05: autenticação baseada em riscos (emissor, não em uso) 06: autenticação baseada em riscos (comerciante , não em uso) visa: 05: autenticado (responsabilidade emissor do cartão) 06: tentativas (responsabilidade emissor do cartão) 07: sem autenticação 3ds (comerciante passivo)

    Exemplo: 1 | String | 1 | |autenticaçãooptions. masterCardAssignedID

    O valor atribuído pela MasterCard e representa programas associados diretamente com placas maestro. Este campo deve ser fornecido no pedido de autorização do comerciante.

    Exemplo: NULL | String | NULL | |autenticaçãooptions. paResStatus

    A mensagem formatada, assinada digitalmente, e enviada a partir do ACS (emissor) para o MPI fornecendo os resultados do emissor MasterCard SecureCode/verificado pela autenticação titular do cartão Visa. Os valores possíveis são: Y-o cartão foi autenticado com êxito via 3-d Secure a-significa que ou (a) a transação foi autenticada com êxito através de uma transação de tentativas seguras 3-d ou (b) o titular do cartão foi solicitado a ativar 3-d seguro durante compras, mas declinou (visto). Os resultados da U-Authentication não estavam disponíveis.

    Exemplo: A | String | A | |autenticaçãooptions. scEnrollmentStatus

    O status de inscrição SecureCode Mastercard. Indica se o emissor do cartão suporta a autenticação do pagador para esta placa. Os valores possíveis são os seguintes: Y-o cartão é elegível para autenticação segura 3-D. N-o cartão não é elegível para autenticação segura 3-D. A pesquisa em U do status de elegibilidade segura do Card 3-D não estava disponível ou o cartão é inaplicável (por exemplo, cartões pré-pagos).

    Exemplo: Y | String | Y | |autenticaçãooptions. signatureVerification

    A verificação de assinatura. Os valores possíveis são os seguintes: Y-indica que a assinatura dos pares foi validada com êxito e o conteúdo da mensagem pode ser confiável. N-indica que para uma variedade de razões (adulteração, expiração do certificado e assim por diante) os pares não puderam ser validados e o resultado não deve ser confiável.

    Exemplo: Y | String | Y | |autenticaçãooptions. XID

    O identificador de transação resultante do processamento de autenticação.

    Exemplo: STdPVjNmZDNwV0ltR3NhZFpwRTA = | String | STdPVjNmZDNwV0ltR3NhZFpwRTA = | |authenticationoptions. SLI

    o indicador de nível de segurança resultante do processamento de autenticação para o código Secure MasterCard

    Exemplo: 222 | String | 222 | |autenticaçãooptions. AAV

    o valor de autenticação correntista resultante do processamento de autenticação para o código Secure MasterCard

    Exemplo: nlna3Zxb2hua2JhZXVqZmZ5bmE = | String | nlna3Zxb2hua2JhZXVqZmZ5bmE = | |autenticaçãooptions. cardVerificationStatus

    O status de verificação de cartão resultante do processamento de autenticação para o código Secure MasterCard. Os seguintes valores são possíveis:


  - Autenticação Y bem-sucedida
  - N-autenticação sem sucesso
  - U-não foi possível executar a autenticação
  - A-tentativas de processamento realizada
  - C-desafio exigido

    Exemplo: Y | String | Y | |pairingId

    O novo pairingId-somente retornado para uma solicitação de checkout expresso

    

Exemplo: 03787bf8cd09e22c3185423a6998abd27069a881 | String | 03787bf8cd09e22c3185423a6998abd27069a881 | |pspTransactionId    

    a ID de transação retornada pelo PSP. Este parâmetro só é devolvido no modelo PSP Push. Use este parâmetro ao fazer uma solicitação de pagamento usando o ponto de extremidade personalizado desde o seu PSP | String |  |


## Marca

* * *

### Masterpass botão e marca
    Detalhes para integrar o botão Masterpass URLs e URLs da marca Masterpass podem ser encontradas nesta seção.


  - Os comerciantes, provedores de serviços e desenvolvedores que procuram integrar a marca Masterpass em seus ambientes de checkout devem se referir aos [requisitos de marca Masterpass.](https://developer.mastercard.com/page/masterpass-branding-requirements)
  - Comerciantes, provedores de serviços e desenvolvedores que integram com Masterpass são obrigados a vincular URLs para Masterpass botões (botão padrão e botão dinâmico), Masterpass marcas e ' saiba mais ' links. Para uma lista de URLs para todos os idiomas suportados do Masterpass, consulte [Masterpass digital activos](/page/masterpass-digital-assets).


#### Botão Masterpass
    O botão Masterpass está disponível apenas em cor cheia e sempre em um fundo preto. Está disponível em um tamanho padrão e em uma escala de tamanhos estendidos para acomodar uma pegada horizontal mais longa. Consulte [Masterpass recursos digitais](https://developer.mastercard.com/page/masterpass-digital-assets) para todos os tamanhos suportados no formato SVG via URLs. Além disso, consulte os [requisitos de marca Masterpass](https://developer.mastercard.com/page/masterpass-branding-requirements) para obter mais informações.

    ! [] (https://Developer.MasterCard.com/Media/DB/2D/48f1ba084afe9afc6f600e04984ee442e7824b4ca03483698a038d11mp Button. png)


##### Exemplo de botão Masterpass
    O seguinte é um exemplo de como um site/app comerciante pode incluir o botão Masterpass.

    Html


  - Html

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<img src="https://masterpass.com/dyn/img/btn/global/mp_chk_btn_147x034px.svg"/>

```
    As URLs do botão Masterpass estão disponíveis na página [recursos digitais Masterpass](/page/masterpass-digital-assets) . Além disso, consulte a página [requisitos de marca Masterpass](https://developer.mastercard.com/page/masterpass-branding-requirements) .


#### Botão dinâmico Masterpass
    Como parte do redesenho do produto, Masterpass está introduzindo um novo botão de design, juntamente com uma capacidade de exibir um personalizado, co-marca dinâmica botão. O botão dinâmico aparece quando uma ação de consumidor qualificado (como checkout, registro ou marketing) é tomada em uma carteira usada anteriormente que ofereça suporte a esse recurso.

    O recurso de botão dinâmico está atualmente disponível para selecionar provedores de carteira e comerciantes que integram a qualquer uma das URLs para exibir o botão Masterpass. A integração com as URLs mais recentes garantirá que a sua página seja compatível com o botão dinâmico. Para obter informações detalhadas sobre como testar o botão dinâmico, consulte [diretrizes de teste Masterpass sandbox](/page/masterpass-sandbox-testing-guidelines).

    ! [] (botão https://Developer.MasterCard.com/Media/B3/AB/88693b7e4b3cbeece25c272e6c32partner. PNG)


#### Masterpass Menezes
    Masterpass é simplificar como os comerciantes podem integrar a marca URLs. A partir de 2017 de junho, os URLs da marca não serão mais específicos de dimensão. Os comerciantes e provedores de serviços serão capazes de usar os URLs em [Masterpass digital activos](https://developer.mastercard.com/page/masterpass-digital-assets#masterpass-mark), que irá apoiar o design responsivo habilitado via formato SVG. Os comerciantes podem especificar a largura e a altura do ativo dentro de seu código/app do local ao lig a estes URLs.

    

Além disso, a marca está agora disponível em configurações horizontais e verticais; e também está disponível em "positivo" (para uso em backgrounds branco/luz) e "Reverse" (para uso em fundo preto/escuro), com ambas as versões com backgrounds transparentes. Caso a marca seja usada em uma interface de usuário onde o tamanho de exibição do logotype é inferior a 48 pontos de largura, então o logotipo pode ser omitido e apenas os círculos MasterCard pode ser usado. Consulte os requisitos de branding aqui [Masterpass requisitos de branding](https://developer.mastercard.com/page/masterpass-branding-requirements) para mais detalhes, você também pode encontrar as URLs aqui [Masterpass ativos digitais](https://developer.mastercard.com/page/masterpass-digital-assets#masterpass-mark).    

    ![](https://developer.mastercard.com/media/f8/6d/43d8a6604ee88b3a12c791079934/mpmark.PNG)


##### Exemplo de Masterpass Mark
    O seguinte é um exemplo de como um site/app comerciante pode incluir a marca Masterpass.

    HTML para Masterpass marca


  - HTML para Masterpass marca
  - CSS para Masterpass marca

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)

    Cópia

    ![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<img src="https://masterpass.com/dyn/img/acc/global/mp_mark_hor_blk.svg" class=”svg-masterpass-mark” alt="Horizontal Masterpass Mark with Black Logotype">

```
    Os URLs da marca Masterpass estão disponíveis na página [Masterpass digital activos](https://developer.mastercard.com/page/masterpass-digital-assets#masterpass-mark) . Além disso, consulte a página [requisitos de marca Masterpass ](https://developer.mastercard.com/page/masterpass-branding-requirements).


### Exibição de emparelhamento
    A exibição de emparelhamento permite ao comerciante dar aos consumidores a opção de conectar sua carteira fora do checkout para habilitar uma experiência de checkout simplificada. Este fluxo está disponível para os comerciantes usando Masterpass Express Checkout.

    O comerciante deve usar o botão Masterpass para iniciar este fluxo. Alternativamente, o comerciante também pode usar a marca Masterpass quando a marca é apresentada dentro de um botão. Um comerciante pode colocar este botão em qualquer lugar do site, exceto em páginas de checkout ou páginas onde o pagamento é iniciado.

    \* \* Nota: \* \* download e hospedagem localmente o botão Masterpass, Mark, e saber mais links é contra as diretrizes de integração Masterpass. Para minimizar o impacto das futuras atualizações de branding, use o link específico do país (indicado acima) para as imagens na página checkout.


### Masterpass "Saiba mais" página
    Além do Masterpass Button e Masterpass Mark, Masterpass também requer comerciantes/prestadores de serviços para fornecer um link para um \* \* "\* \* Saiba mais" página que pode ser usado pelos consumidores para obter informações adicionais sobre Masterpass.

    É recomendável que você coloque o link na próxima proximidade com o botão Masterpass.

    ! [] (https://Developer.MasterCard.com/Media/4D/AC/c147bd894f82a3c62a03cb294cb7mp Button. png)

    O **saber mais**link está disponível para diferentes países em vários idiomas e pode ser acessado a partir de [Masterpass digital activos](/page/masterpass-digital-assets). Consulte também a página [requisitos de marca Masterpass](https://developer.mastercard.com/page/masterpass-branding-requirements) .


## Teste

* * *

### Teste de Masterpass sandbox
    Para testar no ambiente de sandbox Masterpass, você precisará [se inscreve](http://sandbox.masterpass.com/) r para uma conta de carteira de sandbox Masterpass.

    Para obter mais detalhes, consulte [sandbox Testing](https://developer.mastercard.com/page/masterpass-sandbox-testing-guidelines).


### Solucionando problemas

#### Erros comuns
    **204 resposta**


  - Se você receber uma resposta de 204 ao executar Masterpass **postback**, em seguida, você tiver chamado com êxito o resultado de uma transação Masterpass.

    **400 erro**


  - Uma resposta de 400 é uma exceção de validação, o que significa que um campo obrigatório da solicitação de **postback** está ausente.


## Informações adicionais

* * *

### Bandeira do indicador da carteira
    

Um indicador de carteira de três bytes (wid) walletid parâmetro é retornado nas respostas PaymentDataApi e ExpressCheckoutApi. Este valor deve ser passado para o seu banco adquirente, e indicará que os dados de pagamento do consumidor foram fornecidos pelo serviço Masterpass, em vez de ser manualmente entered. Você pode precisar trabalhar com seu provedor de pagamento (adquirente, gateway de pagamento e assim por diante) para entender a melhor forma de lidar com esse elemento de dados. No caso, o adquirente não concluiu a implementação deste elemento, as suas transacções continuarão a processar as-is.Os seguintes elementos de mensagem no sistema de mensagem dual (autorização e compensação) e sistema de mensagem única carregam esta bandeira wid:    


  - Sistema de mensagens dual (autorização) — elemento de dados (de) 48 (dados adicionais — dados privados), subelemento 26 (dados do programa de carteira), subcampo 1 (identificador de carteira)
  - Sistema de mensagens dual (clearing) — PDS 0207 (identificador de carteira)
  - Sistema de mensagem única — de 48 (dados adicionais), subelemento 26 (dados do programa de carteira), subcampo 1 (identificador de carteira)


## Apoio

* * *

### Faqs
    Como podemos fornecer feedback para MasterCard?


  - **Suporte geral Open API** (por exemplo, questões de segurança e como utilizar o openapi em geral): [apisupport@mastercard.com](mailto:apisupport@mastercard.com)
  - **Feedback específico para o comerciante checkout:** [Merchant.Integration@masterpass.com](mailto:merchant.integration@masterpass.com)
  - **Ideias para APIs adicionais que a MasterCard poderia oferecer:** Por favor, visite a nossa área da Comunidade e deixar um post no fórum sobre APIs adicionais ou quaisquer outras sugestões que você pode ter. Nossos fóruns são lidos por e respondidos por desenvolvedores como você. As chances são se você quiser, nós também.

    Alteração do protocolo de criptografia

    A MasterCard está lembrando os clientes sobre uma mudança futura em relação aos protocolos de criptografia suportados para navegadores de Internet e outras integrações que acessam aplicativos e serviços MasterCard. Por favor, veja o artigo completo para detalhes explícitos.

    [Ver artigo completo](/support-article/encryption-protocol-change)

    Eu sou um novo comerciante/PSP. Como faço para se inscrever para começar a aceitar Masterpass?

    Por favor, registre-se para uma conta [aqui](https://developer.mastercard.com/account/sign-up?referrer=masterpass&amp;locale=en_US).

    Como convido novos usuários para o meu projeto Masterpass existente?

    Você pode convidar usuários de adicionar/excluir navegando para a seção [permissões](https://developer.mastercard.com/masterpass/merchant/#/permissions) do painel mercante.

    Para quem é este portal mercante?

    Este portal é independente do usuário e incentiva os desenvolvedores e administradores de negócios a compartilhar um portal abrangente. Os usuários da nossa experiência de legado podem ter várias contas de negócios que foram migradas dos desenvolvedores MC e do portal mercante. Nós incentivamos esses usuários a mover suas informações em uma conta para facilitar o uso de avançar.

    Como faço para criar chaves?

    Sua primeira chave Sandbox é automaticamente criada para você após o registro, juntamente com uma ID checkout (ambiente agnóstico). Você pode encontrar isso na seção [Gerenciamento de chaves](https://developer.mastercard.com/masterpass/merchant/#/keyManagement2) . Não é possível criar chaves de produção até receber acesso à produção.

    E se eu quiser remover um usuário de um projeto Masterpass ativo?

    Você pode remover usuários navegando para a seção [permissões](https://developer.mastercard.com/masterpass/merchant/#/permissions) do painel mercante. Você pode usar esta função para adicionar e remover usuários simplesmente fornecendo seu email address.

    Eu criei previamente uma conta mercante de Masterpass no portal velho. Posso usar meu login antigo?

    Comerciantes e PSP, que implementou com Masterpass antes de agosto de 2017 tiveram suas contas migraram para a nova experiência de embarque. Qualquer endereço de e-mail associado com contas em desenvolvedores MC e do portal mercante foram enviadas instruções para o login. Se você tiver dúvidas sobre suas credenciais de login, entre em contato com [merchan.Integration@masterpass.com](mailto:merchant.integration@masterpass.com)

    Preciso ser compatível com PCI-DSS para aceitar pagamentos com Masterpass?

    Se você é um comerciante que escolhe diretamente a bordo e integrar com Masterpass (ou seja, não usar um prestador de serviços de pagamento para o processamento de pagamento), então você será obrigado a atestar que você é PCI-DSS compatível com a página de perfil de negócios.

    

Se você é um comerciante que não é compatível com PCI-DSS (ou simplesmente não quer receber dados PCI-DSS), então você terá que selecionar um AP Masterpassprovou PSP a partir da queda para baixo na página de perfil de negócios.    

    Se você não ver o seu PSP na queda para baixo, entre em contato conosco e apresentar a sua consulta [aqui.](https://masterpass.com/en-us/merchants.html#!contact) Você pode encontrar mais sobre os requisitos MasterCard PCI-DSS [aqui](https://www.mastercard.us/en-us/merchants/safety-security/security-recommendations/site-data-protection-PCI.html).

    Estou actualmente a bordo e preciso de ajuda. Quem devo contactar?

    Se você estiver tendo problemas com o painel mercante, envie uma consulta para [apisupport@mastercard.com](mailto:apisupport@mastercard.com). No entanto, se suas perguntas são específicas para sua conta mercante, chegar a sua equipe CIS.

    Como faço para relatar um bug?

    Você pode entrar em contato com [Merchant.Integration@masterpass.com](mailto:merchant.integration@masterpass.com). Por favor, use o seguinte formato para relatar um bug: Descrição do problema, resultado esperado, resultado real, etapas para reproduzir, chave do consumidor (se houver), capturas de tela (se houver).


### Não conseguiu encontrar a sua resposta?
    Contacte-nos


### Esta página é útil?
    ![](/img/thumbs_up.svg)

    Sim

    ![](/img/thumbs_down.svg)

    Não

