# MDES serviço ao cliente

Versão 2.0.4

Versão 2.0.4 (mais recente) versão 2.0.3 versão 2-0-2 versão 2

**Interrupção potencial em MDES MTF:** Pode haver interrupções intermitentes entre 16h-22h et 05/15 em MDES MTF.  Relatar problemas para digital.support@mastercard.com

15 de maio de 2018


## Começar

* * *

### Visão geral


O serviço ao cliente MDES fornece recursos de negócios a negócios (B2B) para ajudar os emitentes a resolver questões de consumo relacionadas ao seu cartão digital. Informações e funções estão disponíveis para ajudar a abordar problemas com:


- Digitalização
- Processamento de transações
- Eventos de ciclo de vida

Por exemplo:

- Um consumidor chama seu banco porque suas tentativas de digitalizar seu cartão falharam. A API de pesquisa permite que o emissor identifique o token em questão e verifique o status, para que o consumidor possa ser aconselhado de acordo com as ações de correcção tomadas.
- Um consumidor notifica seu banco que um telefone com sua conta simbólica foi perdido ou roubado. A API de suspensão de token permite que os tokens provisionados contra esse dispositivo sejam suspensos impedindo que outras transações sejam executadas.
- Um consumidor chama seu banco para contestar uma transação simbólica. A API de transações fornece transações feitas durante os últimos 30 dias, permitindo que a transação em questão seja identificada e recuperada.

*Pronto para integrar e começar a usar esta API? Em seguida, contate o representante do CIS (serviços de implementação do cliente) MasterCard.* *Por favor note-para utilizar esta API tem de ter um projecto aberto com o CIS para coordenar as configurações e os testes (se necessário).*


### Principais benefícios


Os recursos fornecidos através desta API incluem:


- Status geral do sistema MDES
- Informações sobre uma tentativa de digitalização
- Informações sobre o status de um token
- Informações sobre um dispositivo no qual o token é digitalizado
- História das ações que foram realizadas em um token
- Histórico de transações recentes para um token
- Capacidade de suspender/cancelar a suspensão de um token
- Capacidade de excluir/desativar um token
- Capacidade de ativar um token que está aguardando ativação
- Capacidade de atualizar o token para mapeamento de bandeja de conta
- Capacidade de escolher um canal de entrega, e reenviar um código de ativação
- Capacidade de adicionar e recuperar comentários
- Capacidade de atualizar o token com uma nova configuração de produto (incluindo a arte do cartão)
- Capacidade de redefinir o PIN móvel (quando aplicável)


### Informações-chave


A API de atendimento ao cliente MDES é projetada em torno do paradigma de tokens e consultas de token único por representantes do serviço ao cliente emissor. Ele não é projetado para processamento em lote como uma alternativa para atualizações de arquivos em massa ou mensagens de rede ISO de alto volume. Para processar lote alto volume de informações de token ou solicitações de gerenciamento do ciclo de vida, use o processo de arquivo em massa 03xx.

A API de atendimento ao cliente foi projetada para uso B2B e para integração em sistemas de negócios cliente. Não é pretendido nem projetado para aplicações do consumidor (B2C), e não deve ser usado desta maneira.

A API de serviço ao cliente MDES é fornecida em três ambientes e você é incentivado a tirar pleno partido de cada um enquanto desenvolve e integra seu aplicativo cliente


- **Sandbox** – ambiente de acesso precoce contendo APIs de simulação de capacidade limitada, destinados a ajudar a integração inicial de risco para novos clientes.
- **MasterCard Test Facility (MTF)** – ambiente de teste de pré-produção que contém a versão de pré-lançamento mais recente das APIs reais, destinada a testes completos de integração antes de se deslocar para a produção.
- **Produção** – ambiente de produção completo que contém a versão mais recente da API de produção.

A API de serviço ao cliente MDES é desenvolvida de forma ágil e atualizada regularmente com as atualizações da plataforma MDES. Todos os esforços são feitos para reter compatibilidade com a frente, uma vez que ocorrem alterações. Para garantir a compatibilidade com a frente, todas as integrações de cliente do serviço de cliente API devem ser flexíveis to a adição de novos elementos opcionais que estão sendo adicionados às solicitações e respostas.

Todos os novos clientes API devem aproveitar o SDK para se conectar à API de serviço ao cliente MDES, selecionando o formato de API preferencial. Os clientes já conectados diretamente à API, e aqueles que se conectaram usando o formato XML, continuarão a ser suportados.


##### Pronto para integrar e começar a usar esta API?


Em seguida, contate o representante do CIS (serviços de implementação do cliente) MasterCard.Por favor note-para usar esta API você deve ter um projeto aberto com o CIS para coordenar as configurações e testes (se necessário).


### Notificações de pré-lançamento


Por favor, encontre as notificações de pré-lançamento [aqui](/page/MDES-customer-service-api-pre-release-notifications).


## Adicionar o SDK ao seu projeto

* * *


Para usar esta API e qualquer um dos códigos de exemplo encontrados nesta página, primeiro você precisará incluir o SDK do serviço de atendimento ao cliente MDES para o idioma que você está usando.



Java
```
<!-- https://mvnrepository.com/artifact/com.mastercard.api/MDES-customer-service -->
<dependency>
    <groupId>com.mastercard.api</groupId>
    <artifactId>MDES-customer-service</artifactId>
    <version>1.0.6</version>
</dependency>

```

## Referência do SDK

* * *

### Busca


Criar

Fornece a capacidade de Pesquisar tokens com base na conta Pan, conta alternativa, identificador, referência exclusiva de token, token, ID de instância do aplicativo de pagamento ou ID de comentário. retorna todos os tokens associados a uma conta de acordo com o escopo da pesquisa indicada Solicito critério. A resposta inclui o estado-chave e dados informativos para cada token, incluindo a referência exclusiva de token que é necessária para atividades de gerenciamento de ciclo de vida subseqüentes token.

Observação-a solicitação da API de pesquisa deve incluir apenas um dos métodos de pesquisa disponíveis Pan conta, referência exclusiva de token, token, ID de instância do aplicativo de pagamento, ID de comentário ou identificador de conta alternativo. Eles não podem ser usados juntos em um único pedido.

Java
```
/**
 *
 * Script-Name: example_MDES_search_token_unique_ref
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_search_token_unique_ref {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SA
```
NDBOX);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("SearchRequest. TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		MAP. Set ("SearchRequest. AuditInfo. userid", "A1435477");		MAP. Set ("SearchRequest. AuditInfo. username", "John Smith");		MAP. Set ("SearchRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("SearchRequest. AuditInfo. Phone", "5555551234");		Search Response = pesquisa. Create (mapa);	out (resposta, "SearchResponse. accounts. Account [0]. AccountPanSuffix "); --> 1234 out (resposta, "SearchResponse. accounts. Account [0]. ExpirationDate "); --> 1215 out (resposta, "SearchResponse. accounts. Account [0]. AlternateAccountIdentifierSuffix "); --> 4300 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenUniqueReference "); --> DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. PrimaryAccountNumberUniqueReference "); --> FWSPMC0000000004793dac803f190a4dca4bad33c90a11d3 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenSuffix "); --> 7639 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. ExpirationDate "); --> 0216 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. AccountPanSequenceNumber "); --> 002 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. DigitizationRequestDateTime "); --> 2015-01-20T18:04:35-06:00 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenActivatedDateTime "); --> 2015-01-20T18:04:35-06:00 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. FinalTokenizationDecision "); --> A saída (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. CorrelationId "); --> 101234 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. CurrentStatusCode "); --> A saída (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. CurrentStatusDescription "); --> Active out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. ProvisioningStatusCode "); --> S out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. ProvisioningStatusDescription "); --> provisionamento com êxito (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenRequestorId "); --> 00212345678 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. Carteiraid "); --> 103 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. PaymentAppInstanceId "); --> 92de9357a535b2c21a3566e446f43c532a46b54c46 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenType "); --> S out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. LastCommentId "); --> 2376 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. Device. DeviceID "); --> 3e5edf24a24ba98e27d43e345b532a245e4723d7a9c4f624e93452c92de9357a535b2c21a3566e446f43c532d34s6 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. Device. DeviceName "); --> John Phone Out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. Device. DeviceType "); --> 09 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. Device. SecureElementId "); --> 92de9357a535b2c21a3566e446f43c532a46b54c46 out (resposta, "SearchResponse. accounts. Account [0]. Tokens. token [0]. TokenDeletedFromConsumerApp "); --> false//este exemplo mostra looping através de SearchResponse. accounts. Account System. out. println ("Este exemplo mostra looping através SearchResponse. accounts. Account");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("SearchResponse. accounts. Account")) {out (item, "AccountPanSuffix");			out (item, "ExpirationDate");			out (item, "AlternateAccountIdentifierSuffix");			out (item, "tokens");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, StringKey) {System. out. println (chave + "-->" + Response. Get (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} public static void Err (cadeia de caracteres) {System. err. println (Message );}}

Java
```
/**
 *
 * Script-Name: example_MDES_search_account_pan
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_search_account_pan {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("SearchRequest.AccountPan", "5412345678901234");		map.set("SearchRequest.ExcludeDeletedIndicator", "false");		map.set("SearchRequest.AuditInfo.UserId", "A1435477");		map.set("SearchRequest.AuditInfo.UserName", "John Smith");		map.set("SearchRequest.AuditInfo.Organization", "Any Bank");		map.set("SearchRequest.AuditInfo.Phone", "5555551234");		Search response = Search.create(map);
} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Java
```
/**
 *
 * Script-Name: example_MDES_search_alternate_account_identifier
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_search_alternate_account_identifier {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	
```
"keyalias";   Para a produção: altere isso para o alias de chave que você escolheu quando você criou sua chave de produção String KeyPassword = "keystorepassword";   Para a produção: mudar isso para o alias chave que você escolheu quando você criou a sua chave de produção InputStream é = FileInputStream novo ("caminho para o seu arquivo de chave privada. p12"); por exemplo,/Users/Yourname/Project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12 ApiConfig. SetAuthentication (OAuthAuthentication novo (consumerKey, é, keyalias, KeyPassword));   Você só precisa definir isso uma vez ApiConfig. setdebug (true);   Habilitar log de ApiConfig. setsandbox de fio http (true); Para produção: Use ApiConfig. setsandbox (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("SearchRequest. AlternateAccountIdentifier", "NL91ABNA0417164300");		MAP. Set ("SearchRequest. AuditInfo. userid", "A1435477");		MAP. Set ("SearchRequest. AuditInfo. username", "John Smith");		MAP. Set ("SearchRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("SearchRequest. AuditInfo. Phone", "5555551234");		Search Response = pesquisa. Create (mapa);} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Java
```
/**
 *
 * Script-Name: example_MDES_search_token
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_search_token {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("SearchRequest.Token", "5598765432109876");		map.set("SearchRequest.AuditInfo.UserId", "A14354773");		map.set("SearchRequest.AuditInfo.UserName", "John Smith");		map.set("SearchRequest.AuditInfo.Organization", "Any Bank");		map.set("SearchRequest.AuditInfo.Phone", "5551234658");		Search response = Search.create(map);
} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(ke
```
y));}public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} public static void Err (cadeia de caracteres) {System. err. println (Message);}}

Java
```
/**
 *
 * Script-Name: example_MDES_search_comment_id
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_search_comment_id {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("SearchRequest.CommentId", "123456");		map.set("SearchRequest.AuditInfo.UserId", "A1435477");		map.set("SearchRequest.AuditInfo.UserName", "John Smith");		map.set("SearchRequest.AuditInfo.Organization", "Any Bank");		map.set("SearchRequest.AuditInfo.Phone", "5555551234");		Search response = Search.create(map);
} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Java
```
/**
 *
 * Script-Name: example_MDES_search_payment_app_id
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_search_payment_app_id {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For produc
```
ção: mudar isso para o alias chave que você escolheu quando você criou a sua chave de produção InputStream é = FileInputStream novo ("caminho para o seu arquivo de chave privada. p12"); por exemplo,/Users/Yourname/Project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12 ApiConfig. SetAuthentication (OAuthAuthentication novo (consumerKey, é, keyalias, KeyPassword));   Você só precisa definir isso uma vez ApiConfig. setdebug (true);   Habilitar log de ApiConfig. setsandbox de fio http (true); Para produção: Use ApiConfig. setsandbox (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("SearchRequest. PaymentAppInstanceId", "645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e");		MAP. Set ("SearchRequest. AuditInfo. userid", "A14354773");		MAP. Set ("SearchRequest. AuditInfo. username", "John Smith");		MAP. Set ("SearchRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("SearchRequest. AuditInfo. Phone", "5551234658");		Search Response = pesquisa. Create (mapa);} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||Searchrequest



| objeto |Ver atributos filho | |SearchRequest do AccountPan



Quando presente, a pesquisa retornará tokens para a conta correspondente a este número de conta primária (Pan), para qualquer provedor ou dispositivo da carteira. Pan será mínimo de 9 dígitos e máximo de 19 dígitos. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: TokenUniqueReference, token, PaymentAppInstanceId, commentId ou AlternateAccountIdentifier.



Exemplo: 5412345678901234 | String |



Preencha com o exemplo | |SearchRequest do TokenUniqueReference



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Quando presente, a pesquisa retornará um token correspondente específico. O campo Tur será uma cadeia de caracteres Char 48. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: AccountPan, token, PaymentAppInstanceId, commentId ou AlternateAccountIdentifier.



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |SearchRequest. token



Quando presente, a pesquisa retornará um token específico. Token será mínimo de 9 dígitos e máximo de 19 dígitos. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: AccountPan, TokenUniqueReference, PaymentAppInstanceId, commentId ou AlternateAccountIdentifier.



Exemplo: 5598765432109876 | String |



Preencha com o exemplo | |SearchRequest do PaymentAppInstanceId



Quando presente, a pesquisa retornará tokens já presentes ou a ser provisionado na instância do aplicativo de pagamento especificado. Observação-isso pode conter o identificador do elemento seguro ou um dispositivo móvel para alguns programas. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: AccountPan, TokenUniqueReference, token, commentId ou AlternateAccountIdentifier.



Exemplo: 645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e | String |



Preencha com o exemplo | |SearchRequest. commentId



Quando presente, a pesquisa retornará um token específico vinculado ao comentário. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: AccountPan, TokenUniqueReference, token, PaymentAppInstanceId ou AlternateAccountIdentifier.



Exemplo: 123456 | String |



Preencha com o exemplo | |SearchRequest do AlternateAccountIdentifier



Quando presente, a pesquisa retornará tokens correspondentes a esse identificador de conta alternativo, para qualquer provedor ou dispositivo de carteira. Identificador de conta alternativo será mínimo 9 e máximo 64 caracteres. Caracteres de espaço não são permitidos. Não pode ser usado em conjunto com qualquer um dos seguintes parâmetros de solicitação de pesquisa: AccountPan, TokenUniqueReference, token, PaymentAppInstanceId ou commentId.





Exemplo: NL91ABNA0417164300 | String |





Preencha com o exemplo | |SearchRequest do FinancialAccountInformation



Quando presente, retorne tokens para a conta correspondente a essas informações de conta financeira, para qualquer provedor ou dispositivo da carteira.



Exemplo: NL91ABNA0417164300 | String |



Preencha com o exemplo | |SearchRequest do ExcludeDeletedIndicator



Indica se os tokens excluídos devem ser excluídos dos resultados da pesquisa. Quando omitido, os tokens excluídos são incluídos nos resultados. "true" indica que os tokens excluídos são excluídos dos resultados da pesquisa. "false" significa que os tokens excluídos são incluídos nos resultados da pesquisa. 5 caracteres de comprimento, Max.



Exemplo: true | String |



Preencha com o exemplo | |SearchRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |SearchRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |SearchRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |SearchRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |SearchRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||Searchresponse



| objeto | Ver atributos filho | |SearchResponse. contas



| objeto | Ver atributos filho | |SearchResponse. accounts. Account []



Ao Pesquisar pelo Pan da conta ou pelo ID de instância do aplicativo de pagamento, a resposta da pesquisa pode conter mais de um token. Cada token individual pode ser atualizado durante seu tempo de vida e associado a um Pan de conta diferente, ou dada uma nova data de expiração. Tokens diferentes dentro de uma única resposta de pesquisa podem, portanto, ter diferentes panelas de conta e/ou datas de expiração. Os objetos de conta são usados para agrupar tokens que têm exatamente a mesma data de expiração Pan e conta da conta.| array | Ver atributos filho | |SearchResponse. accounts. Account []. AccountPanSuffix



Últimos 4 dígitos da conta Pan mapeado (ou a ser mapeado) para token (s). String tem 4 caracteres.



Exemplo: 1234 | String | 1234 | |SearchResponse. accounts. Account []. FinancialAccountSuffix



Últimos 4 dígitos das informações da conta financeira mapeadas (ou a serem mapeadas) para token (s). Campo condicional. Presente quando o mapeamento está vinculado a uma conta financeira.



Exemplo: 1234 | String | 1234 | |SearchResponse. accounts. Account []. CountryCode



O país da conta financeira. Expresso como um código de três letras (Alpha-3) do país, conforme definido na norma ISO 3166-1. Campo condicional. Presente quando o mapeamento está vinculado a uma conta financeira.



Exemplo: | String | Pt | |SearchResponse. accounts. Account []. InterbankCardAssociationId



A identificação atribuída pela MasterCard à instituição financeira. Campo condicional. Presente quando o mapeamento está vinculado a uma conta financeira. Comprimento 3-11 números.



Exemplo: 12345678901 | String | 12345678901 | |SearchResponse. accounts. Account []. Institutionname



O nome da instituição financeira associada à conta. Campo condicional. Presente quando o mapeamento está vinculado a uma conta financeira.



Exemplo: instituição financeira 1 | String | Instituição financeira 1 | |SearchResponse. accounts. Account []. Expirationdate



Data de expiração do Pan da conta mapeada (ou a ser mapeado) para token (s). Formato MMYY.



Exemplo: 1215 | String | 1215 | |SearchResponse. accounts. Account []. AlternateAccountIdentifierSuffix





O identificador de conta alternativo é uma referência amigável de cartão a uma conta bancária. Ele é normalmente usado para identificar tokens associados quando o titular do cartão não tem conhecimento da sua conta Pan. O sufixo do identificador de conta alternativo expõe apenas os últimos caracteres do identificador completo, a fim de proteger oidentificador completo de possíveis fraudes. O sufixo pode ter até 8 caracteres de comprimento.





Exemplo: 4300 | String | 4300 | |SearchResponse. accounts. Account []. Tokens



| objeto | Ver atributos filho | |SearchResponse. accounts. Account []. Tokens. token []



| array | Ver atributos filho | |SearchResponse. accounts. Account []. Tokens. token []. TokenUniqueReference



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Campo condicional, presente quando atribuído com êxito. 48 seqüência de caracteres.



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |SearchResponse. accounts. Account []. Tokens. token []. PrimaryAccountNumberUniqueReference



Referência única para a conta Pan originalmente digitalizada. Campo condicional, presente quando atribuído com êxito.



Exemplo: FWSPMC0000000004793dac803f190a4dca4bad33c90a11d3 | String | FWSPMC0000000004793dac803f190a4dca4bad33c90a11d3 | |SearchResponse. accounts. Account []. Tokens. token []. TokenSuffix



Últimos 4 dígitos de token em uma seqüência de caracteres 4. Campo condicional, presente uma vez que o token foi designado para a digitalização.



Exemplo: 7890 | String | 7890 | |SearchResponse. accounts. Account []. Tokens. token []. Expirationdate



Data de validade do token. Campo condicional, presente uma vez que o token foi designado para a digitalização. Seqüência de quatro dígitos. Formatar "mmyy".



Exemplo: 1016 | String | 1016 | |SearchResponse. accounts. Account []. Tokens. token []. AccountPanSequenceNumber



O número de seqüência de Pan da conta associado a um token específico, conforme fornecido para MDES anteriormente pelo emissor. Pode ser usado para distinguir entre vários titulares de cartão para uma única conta Pan, para representar um número de emissão de um cartão específico, ou para distinguir entre os produtos de cartões diferentes, como débito ou crédito, que compartilham a mesma conta Pan. Campo condicional, presente quando atribuído com êxito. 3 caracteres de comprimento, Max. Suportados valores-000 para 099.



Exemplo: 2 | String | 2 | |SearchResponse. accounts. Account []. Tokens. token []. ActivationCodeExpirationDateTime



Data e hora em que um código de ativação irá expirar. Campo condicional, não presente para tokens de CAF, e somente presente quando um código de ativação foi gerado e ativação ainda não ocorreu. A data e a hora podem estar no futuro ou no passado. String em formato ISO 8601 – aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |SearchResponse. accounts. Account []. Tokens. token []. Correlationid



Valor que vincula as mensagens de pre-digitalização geradas durante o provisionamento. Campo condicional, não presente para tokens de CAF. 14 char String.



Exemplo: 98765432101234 | String | 98765432101234 | |SearchResponse. accounts. Account []. Tokens. token []. CurrentStatusCode



Status atual do token. Valores válidos: "U"-não mapeado. O token ainda não foi vinculado ao Pan da conta. O processo de tokenização está ' em andamento '."A"-ativo. O token está vinculado ao Pan da conta e pode iniciar novas transações a serem autorizadas."S"-suspenso. O token está vinculado ao Pan da conta, mas não pode executar transações a pedido de um ou mais suspensórios."D"-excluído. O token é excluído logicamente, mas ainda está vinculado ao Pan da conta para fins de processamento de transações após autorização.



Exemplo: A | String | A | |SearchResponse. accounts. Account []. Tokens. token []. CurrentStatusDescription



Descrição do status atual.



Exemplo: active | String | Activo | |SearchResponse. accounts. Account []. Tokens. token []. CurrentStatusDateTime



Data e hora em que o status foi atualizado.  String, formato ISO 8601 – aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |SearchResponse. accounts. Account []. Tokens. token []. DigitizationRequestDateTime



Data e hora do pedido inicial de digitalização da conta Pan para este token. Campo condicional, não presente para tokens de CAF. String, em formato ISO 8601 – aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |SearchResponse. accounts. Account []. Tokens. token []. FinalTokenizationDecision





Decisão final relacionada com a digitalização da conta Pan para esteToken. Uma seqüência de caracteres. Valores válidos: "D"-a digitalização foi recusada "A"-a digitalização foi aprovada "R"-a digitalização foi aprovada, mas a autenticação necessária antes da ativação.Campo condicional, não presente para tokens de CAF.  Observação-Esta informação está atualmente sujeita a processos de arquivamento e estará presente por apenas 1 ano após a digitalização.





Exemplo: A | String | A | |SearchResponse. accounts. Account []. Tokens. token []. LastCommentId



Identificador do último comentário associado com o token.



Exemplo: ABC123456 | String | ABC123456 | |SearchResponse. accounts. Account []. Tokens. token []. PaymentAppInstanceId



Identificador da instância do aplicativo de pagamento dentro de um dispositivo que será provisionado com um token. Observação-isso pode conter o identificador do elemento seguro ou um dispositivo móvel para alguns programas. Opcional, não presente para tokens do Caf, e somente presente quando fornecido pelo fornecedor do App do pagamento.  48 caracteres String.



Exemplo: 645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e | String | 645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e | |SearchResponse. accounts. Account []. Tokens. token []. ProvisioningStatusCode



Status de provisionamento atual do token. Valores válidos: "P"-token que está sendo preparado "T"-aguardando aceitação do titular dos termos e condições "D"-token que está sendo entregue ao provedor de carteira ou dispositivo "A"-aguardando ativação "S"-provisionamento bem-sucedido "F"-provisionamento falhou.Observação-a ordem dos status acima não indica nenhuma ordem de transições de status. Campo condicional, não presente para tokens de CAF.



Exemplo: P | String | P | |SearchResponse. accounts. Account []. Tokens. token []. ProvisioningStatusDescription



Descrição do status de provisionamento. Campo condicional, não presente para tokens de CAF.



Exemplo: provisionamento bem-sucedido | String | Provisionamento bem-sucedido | |SearchResponse. accounts. Account []. Tokens. token []. StorageTechnology



A arquitetura ou a tecnologia usada para armazenamento de token. Valores válidos: "D"-memória do dispositivo "P"-memória do dispositivo protegida pelo módulo Trusted Platform (TPM) "H"-servidor "E"-ambiente de execução confiável (tee) "S"-elemento seguro (se) "V"-ambiente de execução virtual (Vee)



Exemplo: S | String | S | |SearchResponse. accounts. Account []. Tokens. token []. Suspensórios



| objeto | Ver atributos filho | |SearchResponse. accounts. Account []. Tokens. token []. Suspensórios. suspender []



Suspender (s) do token quando o status atual do token é suspenso. Campo condicional, somente presente quando o mapeamento de token é suspenso. Valores válidos: "I"-o emissor solicitou suspensão simbólica."W"-solicitante de token (incluindo o provedor de carteira) solicitou suspensão simbólica."C"-o titular solicitou suspensão simbólica."P"-o serviço de validação de PIN móvel solicitou suspensão simbólica. Ocorre quando o titular do cartão entrou no seu PIN móvel incorrectamente demasiadas vezes enquanto executava uma transacção."M"-o serviço de validação móvel PIN Change solicitou suspensão simbólica. Ocorre quando o titular do cartão entrou no seu PIN móvel incorrectamente demasiadas vezes enquanto altera o seu PIN móvel.



Exemplo: I | array | I | |SearchResponse. accounts. Account []. Tokens. token []. TokenActivatedDateTime



Data e hora em que o token foi ativado. Campo condicional, presente somente uma vez que o token foi ativado. String em formato ISO 8601 – aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |SearchResponse. accounts. Account []. Tokens. token []. TokenAssuranceLevel



Indica o nível de identificação e verificação realizado para validar o titular do cartão e a conta do titular do cartão no momento em que o token foi emitido (ou em qualquer subsquent tempo após a emissão).  Somente presente quando um token tem um nível de garantia de token atribuído.  Os valores suportados são 0 (não autenticados) e non-zero (autenticado).



Exemplo: 1 | String | 1 | |SearchResponse. accounts. Account []. Tokens. token []. TokenRequestorId



Per EMV co, a entidade reconhecida exclusivamente pelo MasterCard como o provedor de serviços de token.  String, até 11 caracteres.



Exemplo: 2.12345678 E8 | String | 2.12345678 E8 | |SearchResponse. accounts. Account []. Tokens. token []. TokenRequestorName



O nome legal do solicitante de token. Pode haver mais de uma ID do solicitante de token por nome do solicitante de token (nome legal). Portanto, é importante usar os dois parâmetros para identificar exclusivamente um solicitante de token.  String, até 100 caracteres.



Exemplo: popular High Street comerciante | String | Popular High Street comerciante | |SearchResponse. accounts. Account []. Tokens. token []. Tokentype



Tipo de token. Valores válidos: "S"-token de elemento seguro incorporado "C"-token de pagamentos baseados em nuvem MasterCard "F"-token de CAF.



Exemplo: S | String | S | |SearchResponse. accounts. Account []. Tokens. token []. Carteiraid



Identificador do provedor de carteira que solicitou a digitalização ou a tokenização. Campo condicional, não presente para tokens do Caf, e somente presente quando fornecido pelo fornecedor do App do pagamento.



Exemplo: 123 | String | 123 | |SearchResponse. accounts. Account []. Tokens. token []. Dispositivo



| objeto | Ver atributos filho | |SearchResponse. accounts. Account []. Tokens. token []. Device. DeviceID



Número de série do dispositivo provisionado com o token. Pode ser mascarado. Campo condicional, não presente para tokens do Caf, e somente presente quando fornecido por um fornecedor da carteira. Pode ser mascarado (pelo fornecedor da carteira).Exemplo (desmascarado) "C2ZBY14310005664". Exemplo (mascarado) "xxxxY1431xxxxxxx".



Exemplo: C2ZBY14310005664 | String | C2ZBY14310005664 | |SearchResponse. accounts. Account []. Tokens. token []. Device. DeviceName



Apelido do dispositivo provisionado com o token. Campo condicional, não presente para tokens do Caf, e somente presente quando fornecido pelo fornecedor do App do pagamento.



Exemplo: telefone de John | String | Telefone de John | |SearchResponse. accounts. Account []. Tokens. token []. Device. DeviceType



Tipo do dispositivo provisionado com o token.  Observação: os emitentes devem estar cientes de que novos valores podem ser introduzidos a qualquer momento e os emitentes devem programar para esperar novos valores na resposta da API de pesquisa sem causar impacto. Observe também a presença de um valor ' indefinido ', "99", que é um tipo de dispositivo que ainda não está definido.  Ele é usado para permitir que os solicitantes de token para introduzir um novo tipo de dispositivo que ainda não é conhecimento público.  Valores válidos: "03"-Assista "09"-Mobile Phone ou smartphone com um fixo (não-removível) elemento seguro não controlada pelo operador de rede móvel "13"-Tablet ou e-Reader com um fixo (não-removível) elemento seguro não controlada pelo operador de rede móvel"14"-celular ou smartphone com um aplicativo de pagamento em execução em um processador de host "15"-Tablet ou E-book com um aplicativo de pagamento em execução em um processador de host "16"-Mobile Phone ou smartphone com uma aplicação de pagamento em execução no tee de um processador host "17" -Tablet ou E-book com uma aplicação de pagamento em execução no tee de um processador host "18"-Assista com uma aplicação de pagamento em execução no tee de um anfitrião processador "19"-Assista com um pedido de pagamento em execução em um processador host "21"-telefone "22"-Tablet "23"-Watch "24 "-Adesivo" 25 "-computador pessoal" 26 "-dispositivo periférico" 27 "-tag" 28 "-jóias" 29 "-acessório de moda" 30 "-vestuário" 31 "-aparelho doméstico" 32 "-veículo" 33 "-Media ou dispositivo de jogo" 99 "-campo condicional indefinido, não presente para tokens de CAF, e só PR ESENT quando fornecido pelo provedor de aplicativo de pagamento.



Exemplo: 14 | String | 14 | |SearchResponse. accounts. Account []. Tokens. token []. Device. SecureElementId



Identificador do elemento seguro provisionado com o token. Campo condicional, não presente para tokens de CAF, e somente presente quando o token é configurado para um elemento seguro.



Exemplo: 92de9357a535b2c21a3566e446f43c532a46b54c46 | String | 92de9357a535b2c21a3566e446f43c532a46b54c46 | |SearchResponse. accounts. Account []. Tokens. token []. TokenDeletedFromConsumerApp



Indica se ou não um token foi excluído do aplicativo do consumidor pelo solicitante de token. Observação-Esta é uma "exclusão suave" que não afeta o status do token real. O token ainda pode estar ativo no sistema. Valores suportados-true, false



Exemplo: false | String | false |


### Ativar token


Criar





Usado para ativar um token para uma digitalização que foi aprovado e provisionado, mas requer autenticação de titular de cartão adicional antes da ativação. Se o provisionamento não foi concluído com êxito, a ativação não pode ser realizada usando a API de serviço ao cliente. Espera-se que um titular de cartão Complete o processo de autenticação usando o Call Center de um emissor ou usando um aplicativo móvel fornecido pelo emissor, e somente então o emissor usará essa API para ativar o token.





Java
```
/**
 *
 * Script-Name: example_MDES_token_activate_token_unique_ref
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_activate_token_unique_ref {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenActivateRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenActivateRequest.CommentText", "Confirmed cardholder identity.");		map.set("TokenActivateRequest.ReasonCode", "C");		map.set("TokenActivateRequest.AuditInfo.UserId", "A1435477");		map.set("TokenActivateRequest.AuditInfo.UserName", "John Smith");		map.set("TokenActivateRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenActivateRequest.AuditInfo.Phone", "5555551234");		TokenActivate response = TokenActivate.create(map);	out(response, "TokenActivateResponse.Token.TokenUniqueReference"); //-->DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c		out(response, "TokenActivateResponse.Token.CommentId"); //-->1234} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Java
```
/**
 *
 * Script-Name: example_MDES_token_activate_pan_payment_app
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
im
```
Port com. MasterCard. API. Core. Model. map. \*;importar com. MasterCard. API. Core. Security. OAuth. OAuthAuthentication;importação java.IO. \*;Import com. MasterCard. API. MDEScustomerservice. \*;Public Class example\_MDES\_token\_activate\_pan\_payment\_app {Public estático void main (String [] args) lança exceção {String consumerKey = "sua chave de consumidor";   Você deve copiar este de "minhas chaves" em sua página do projeto por exemplo UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY! fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa String keyalias = "keyalias";   Para a produção: altere isso para o alias de chave que você escolheu quando você criou sua chave de produção String KeyPassword = "keystorepassword";   Para a produção: mudar isso para o alias chave que você escolheu quando você criou a sua chave de produção InputStream é = FileInputStream novo ("caminho para o seu arquivo de chave privada. p12"); por exemplo,/Users/Yourname/Project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12 ApiConfig. SetAuthentication (OAuthAuthentication novo (consumerKey, é, keyalias, KeyPassword));   Você só precisa definir isso uma vez ApiConfig. setdebug (true);   Habilitar log de ApiConfig. setsandbox de fio http (true); Para produção: Use ApiConfig. setsandbox (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("TokenActivateRequest. AccountPan", "5412345678901234");		MAP. Set ("TokenActivateRequest. PaymentAppInstanceId", "645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e");		MAP. Set ("TokenActivateRequest. CommentText", "identidade de titular de cartão confirmada.");		MAP. Set ("TokenActivateRequest. ReasonCode", "A");		MAP. Set ("TokenActivateRequest. AuditInfo. userid", "A14354773");		MAP. Set ("TokenActivateRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenActivateRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenActivateRequest. AuditInfo. Phone", "5556789876");		TokenActivate Response = TokenActivate. Create (mapa);} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenActivateRequest



| objeto |Ver atributos filho | |TokenActivateRequest do TokenUniqueReference



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres. Campo condicional, presente quando AccountPan e PaymentAppInstanceId não estão presentes.



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenActivateRequest do AccountPan



A bandeja de conta do token a ser ativado. Campo condicional, deve estar presente quando PaymentAppInstanceId está presente. Não deve estar presente quando TokenUniqueReference está presente. O Pan será o mínimo de 9, no máximo 19 dígitos.



Exemplo: 5412345678901234 | String |



Preencha com o exemplo | |TokenActivateRequest do PaymentAppInstanceId



Identificador da instância do aplicativo de pagamento dentro de um dispositivo que será provisionado com um token. Observação-isso pode conter o identificador do elemento seguro ou um dispositivo móvel para alguns programas. Campo condicional, deve estar presente quando AccountPan está presente. Não deve estar presente quando TokenUniqueReference está presente.  48 caracteres String.



Exemplo: 645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e | String |



Preencha com o exemplo | |TokenActivateRequest do CommentText



Comentário relacionado à ativação deste token. Comprimento máximo de 500.



Exemplo: ativado após confirmar a identidade do titular do cartão | String |



Preencha com o exemplo | |TokenActivateRequest do ReasonCodeREQUIRED





Razão para a ativação. Valores válidos: "A" = titular da autenticação com êxito antes da ativação."C" = titular do cartão com êxito autenticado com um agente de serviço ao cliente antes da ativação.





Exemplo: A | String |



Preencha com o exemplo | |TokenActivateRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenActivateRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenActivateRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenActivateRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenActivateRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenActivateResponse



| objeto | Ver atributos filho | |TokenActivateResponse. token



| objeto | Ver atributos filho | |TokenActivateResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenActivateResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Atualização de token


Criar



Usado para atualizar informações de mapeamento de Pan de conta ou identificação de configuração de produto do emissor associada a um token provisionado. Para atualizar um token específico, a API deve ser solicitada usando a referência exclusiva do token. Para atualizar todos os tokens mapeados para uma conta específica Pan, a API deve ser solicitada usando a conta Pan. Em ambos os casos, as atualizações só serão aplicadas a tokens em estado ativo ou suspenso, não aqueles em andamento ou excluído estado. Ao atualizar as informações de mapeamento de Pan da conta, o Pan da conta, a data de validade e o número de seqüência, podem ser atualizados individualmente ou em qualquer combinação. Somente as informações fornecidas serão atualizadas. O mapeamento de conta só atualizará um Pan de conta para uma nova conta Pan quando ambos estiverem no mesmo intervalo de conta.



Java
```
/**
 *
 * Script-Name: example_MDES_token_update_pan_exp_token_unique_ref
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_token_update_pan_exp_token_unique_ref {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiC
```
onfig. SetAuthentication (novo OAuthAuthentication (consumerKey, is, keyalias, senha));   Você só precisa definir isso uma vez ApiConfig. setdebug (true);   Habilitar log de ApiConfig. setsandbox de fio http (true); Para produção: Use ApiConfig. setsandbox (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("TokenUpdateRequest. TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		MAP. Set ("TokenUpdateRequest. NewAccountPan", "5412345678908888");		MAP. Set ("TokenUpdateRequest. ExpirationDate", "0519");		MAP. Set ("TokenUpdateRequest. AccountPanSequenceNumber", "1");		MAP. Set ("TokenUpdateRequest. UpdateWalletProviderIndicator", "1");		MAP. Set ("TokenUpdateRequest. CommentText", "identidade de titular de cartão confirmada.");		MAP. Set ("TokenUpdateRequest. AuditInfo. userid", "A1435477");		MAP. Set ("TokenUpdateRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenUpdateRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenUpdateRequest. AuditInfo. Phone", "5555551234");		TokenUpdate Response = TokenUpdate. Create (mapa);	out (resposta, "TokenUpdateResponse. Tokens. token [0]. TokenUniqueReference "); --> DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c out (resposta, "TokenUpdateResponse. Tokens. token [0]. Comentárioid "); --> 2345//este exemplo mostra looping através de TokenUpdateResponse. Tokens. token System. out. println ("Este exemplo mostra looping através TokenUpdateResponse. Tokens. token");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("TokenUpdateResponse. Tokens. token")) {out (item, "TokenUniqueReference");			out (item, "comentarid");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Java
```
/**
 *
 * Script-Name: example_MDES_token_update_pan_exp_current_pan
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_update_pan_exp_current_pan {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenUpdateRequest.CurrentAcco
```
untPan "," 1234567890123456 ");		MAP. Set ("TokenUpdateRequest. NewAccountPan", "5412345678908888");		MAP. Set ("TokenUpdateRequest. ExpirationDate", "1219");		MAP. Set ("TokenUpdateRequest. AccountPanSequenceNumber", "1");		MAP. Set ("TokenUpdateRequest. CommentText", "o titular do cartão tem uma nova conta Pan.");		MAP. Set ("TokenUpdateRequest. AuditInfo. userid", "A1435477");		MAP. Set ("TokenUpdateRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenUpdateRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenUpdateRequest. AuditInfo. Phone", "555 1234");		TokenUpdate Response = TokenUpdate. Create (mapa);} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Java
```
/**
 *
 * Script-Name: example_MDES_token_update_issuer_prod_config_single_token_by_token_unique_ref
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_update_issuer_prod_config_single_token_by_token_unique_ref {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenUpdateRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenUpdateRequest.IssuerProductConfigurationId", "ANYGOLD101");		map.set("TokenUpdateRequest.CommentText", "Update gold artwork");		map.set("TokenUpdateRequest.AuditInfo.UserId", "A1435477");		map.set("TokenUpdateRequest.AuditInfo.UserName", "John Smith");		map.set("TokenUpdateRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenUpdateRequest.AuditInfo.Phone", "555 1234");		TokenUpdate response = TokenUpdate.create(map);
} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->
```
"+ Map. Get (chave));}public static void Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Java
```
/**
 *
 * Script-Name: example_MDES_token_update_issuer_prod_config_token_by_pan
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_update_issuer_prod_config_token_by_pan {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenUpdateRequest.CurrentAccountPan", "1234567890123456");		map.set("TokenUpdateRequest.IssuerProductConfigurationId", "ANYGOLD101");		map.set("TokenUpdateRequest.CommentText", "Update gold artwork");		map.set("TokenUpdateRequest.AuditInfo.UserId", "A1435477");		map.set("TokenUpdateRequest.AuditInfo.UserName", "John Smith");		map.set("TokenUpdateRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenUpdateRequest.AuditInfo.Phone", "555 1234");		TokenUpdate response = TokenUpdate.create(map);
} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenUpdateRequest



| objeto |Ver atributos filho | |TokenUpdateRequest do TokenUniqueReference



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Campo condicional, usado para atualizar um único token e não usado quando CurrentAccountPan está presente. Comprimento 48 caracteres.



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenUpdateRequest do CurrentAccountPan



Pan conta corrente do (s) token (s) a ser atualizado. Campo condicional, usado para atualizar todos os tokens mapeados para uma única conta Pan e não deve estar presente quando TokenUniqueReference está presente. Comprimento 9-19 caracteres.



Exemplo: 5412345678901234 | String |



Preencha com o exemplo | |TokenUpdateRequest do NewAccountPan



Nova conta Pan a ser aplicado ao token atualizado (s) se houver de fato uma nova conta Pan. Opcional se atualizar data de expiração ou número de seqüência Pan. Comprimento 9-19 caracteres.



Exemplo: 5412345678908888 | String |





Preencha com o exemplo | |TokenUpdateRequest do CurrentFinancialAccountInformation





A informação de conta financeira atual o (s) token (s) de quem deve ser atualizado para um novo identificador de conta financeira. Campo condicional, usado para atualizar todos os tokens mapeados para uma única conta financeira e não deve estar presente quando TokenUniqueReference ou CurrentAccountPan está presente.| objeto |Ver atributos filho | |TokenUpdateRequest. CurrentFinancialAccountInformation. FinancialAccountId



Identificador de conta financeira atual do (s) token (s) a ser atualizado. Campo condicional, usado para atualizar todos os tokens mapeados para uma única conta financeira e não deve estar presente quando TokenUniqueReference ou CurrentAccountPan está presente.



Exemplo: NL91ABNA0417164300 | String |



Preencha com o exemplo | |TokenUpdateRequest. CurrentFinancialAccountInformation. InterbankCardAssociationId



Atual ICA associado com o financeiro do (s) token (s) a ser atualizado. Campo condicional, usado para atualizar todos os tokens mapeados para uma única conta financeira e deve estar presente quando CurrentFinancialAccountInformation. FinancialAccountId está presente. Comprimento 3-11 números.



Exemplo: 12345678901 | String |



Preencha com o exemplo | |TokenUpdateRequest. CurrentFinancialAccountInformation. CountryCode



Código do país atual associado ao financeiro do (s) token (s) a ser atualizado. Expresso como um código de três letras (Alpha-3) do país, conforme definido na norma ISO 3166-1. Campo condicional, usado para atualizar todos os tokens mapeados para uma única conta financeira e deve estar presente quando CurrentFinancialAccountInformation. FinancialAccountId está presente.



Exemplo: | String |



Preencha com o exemplo | |TokenUpdateRequest do NewFinancialAccountId



Novo identificador de conta financeira a ser aplicado ao (s) token (s) atualizado (s) se houver de fato novo identificador de conta financeira. Campo condicional, deve estar presente se CurrentFinancialAccountInformation campos estão presentes.



Exemplo: NL91ABNA0417164301 | String |



Preencha com o exemplo | |TokenUpdateRequest do ExpirationDate



Nova data de expiração a ser aplicada ao token (s) atualizado (s). Campo condicional, não deve estar presente quando IssuerProductConfigurationId está presente. Opcional se atualizando o mapeamento Pan ou o número de seqüência Pan. Comprimento máximo 4 caracteres.



Exemplo: 1215 | String |



Preencha com o exemplo | |TokenUpdateRequest do AccountPanSequenceNumber



Novo número de seqüência de Pan a ser aplicado ao token (s) atualizado (s). Campo condicional, não deve estar presente quando IssuerProductConfigurationId está presente. Opcional se atualizar mapeamento de Pan ou data de expiração. Comprimento máximo 3 caracteres.



Exemplo: 3 | String |



Preencha com o exemplo | |TokenUpdateRequest do IssuerProductConfigurationId



Novo ID de configuração do produto a ser aplicado ao (s) token (s) atualizado (s). Campo condicional, não deve estar presente se algum dos seguintes estiver presente-NewAccountPan, ExpirationDate, AccountPanSequenceNumber. Comprimento máximo de 10 caracteres.



Exemplo: ANYGOLD101 | String |



Preencha com o exemplo | |TokenUpdateRequest do UpdateWalletProviderIndicator



Indica se as informações de token atualizadas devem ser fornecidas ao provedor de carteira. Valores válidos: "0"-passe as informações atualizadas para o provedor de carteira "1"-não passe as informações atualizadas para o provedor de carteira.Parâmetro opcional. O padrão é 1 se não estiver presente.



Exemplo: 0 | String |



Preencha com o exemplo | |TokenUpdateRequest do CommentText



Comentário relacionado ao (s) token (s) atualizado (s). Comprimento máximo 500 caracteres.



Exemplo: atualização ouro artwork | String |



Preencha com o exemplo | |TokenUpdateRequest do ReasonCode



A razão para a atualização. Necessário.



Exemplo: Lost token | String |



Preencha com o exemplo | |TokenUpdateRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenUpdateRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenUpdateRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenUpdateRequest. AuditInfo. OrganizationREQUIRED





Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionad a solicitação de API pertence. String de até 200 caracteres.





Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenUpdateRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenUpdateResponse



| objeto | Ver atributos filho | |TokenUpdateResponse. Tokens



| objeto | Ver atributos filho | |TokenUpdateResponse. Tokens. token []



| array | Ver atributos filho | |TokenUpdateResponse. Tokens. token []. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenUpdateResponse. Tokens. token []. Comentárioid



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Suspender token


Criar



Usado para suspender um token ativo para que ele não pode iniciar qualquer newtransactions. Todas as autorizações para um token suspenso serão recusadas. Tokens podem ser suspensos por múltiplo partes (suspensórios) simultaneamente. O status de token é atualizado de ativo para suspenso quando o firstsuspender dispara uma ação de suspender. Suspensórios adicionais podem adicionar theirsuspend ação para a lista de suspensórios. Os Suspenders podem cancelar suspender onlytheir própria ação de suspensão. Todos os suspensórios precisam executar um unsuspendeaction para mover um token de suspenso para ativo. O status do token vaisó alterar quando o último suspender tiver suspendido o token.



Para os tokens de CAF, os dois únicos suspensórios suportados são emissor e tokenrequestor.



Para tokens de pagamento da Apple, existem algumas diferenças de comportamento versus os princípios gerais. Um emissor pode adicionar-se como um suspensório para atoken já suspenso por um titular de cartão, como acima. No entanto, um cardholdercannot suspender um token já suspenso pelo emissor. Como um SpecialCase para a Apple Pay, um emissor pode cancelar a suspensão (substituir) um token alreadysuspended por um titular de cartão. No entanto, um titular de cartão não pode suspender atoken já suspenso pelo emissor.



Java
```
/**
 *
 * Script-Name: example_MDES_token_suspend
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_suspend {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenSuspen
```
dRequest. TokenUniqueReference "," DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c ");		MAP. Set ("TokenSuspendRequest. CommentText", "suspeita de transações fraudulentas relatadas.");		MAP. Set ("TokenSuspendRequest. ReasonCode", "T");		MAP. Set ("TokenSuspendRequest. AuditInfo. userid", "A1435477");		MAP. Set ("TokenSuspendRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenSuspendRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenSuspendRequest. AuditInfo. Phone", "5555551234");		TokenSuspend Response = TokenSuspend. Create (mapa);	out (resposta, "TokenSuspendResponse. token. TokenUniqueReference"); --> DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c out (resposta, "TokenSuspendResponse. token. commentId"); --> 1234} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenSuspendRequest



| objeto |Ver atributos filho | |TokenSuspendRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenSuspendRequest do CommentText



Comentário relacionado à suspensão.



Exemplo: cartão relatado transações fraudulentas.| String |



Preencha com o exemplo | |TokenSuspendRequest do ReasonCodeREQUIRED



A razão para a ação. Valores válidos: "L"-o dispositivo de token relatado perdeu."S"-o cartão reportou um token roubado."T"-emissão ou titular de cartão relatado transações token fraudulentas."Z"-outro.



Exemplo: T | String |



Preencha com o exemplo | |TokenSuspendRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenSuspendRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenSuspendRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenSuspendRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenSuspendRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenSuspendResponse



| objeto | Ver atributos filho | |TokenSuspendResponse. token



| objeto | Ver atributos filho | |TokenSuspendResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenSuspendResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Não suspender token


Criar





Usado para cancelar a suspensão ou retomar um token suspenso e devolvê-lo ao estado ativo onde possonitiate novas transações. Tokens podem ser suspensos por múltiplo partes (suspensórios) simultaneamente. O tokenstatus é atualizada de ativo para suspenso quando o primeiro suspendertriggers uma ação de suspender. Os suspensórios adicionais podem adicionar seus suspendeaction à lista de suspensórios. Os suspensórios podem cancelar a suspensão apenas p.m. suspender ação. Todos os suspensórios precisam executar uma ação de cancelamento de suspensão para mover um token de suspenso para ativo. O status do token será onlychange quando o último suspender tiver suspendido o token.





Para os tokens de CAF, os dois únicos suspensórios suportados são emissor e tokenrequestor.



Para tokens de pagamento da Apple, existem algumas diferenças de comportamento versus os princípios gerais. Um emissor pode adicionar-se como um suspensório para atoken já suspenso por um titular de cartão, como acima. No entanto, um cardholdercannot suspender um token já suspenso pelo emissor. Como um SpecialCase para a Apple Pay, um emissor pode cancelar a suspensão (substituir) um token alreadysuspended por um titular de cartão. No entanto, um titular de cartão não pode suspender atoken já suspenso pelo emissor.



Java
```
/**
 *
 * Script-Name: example_MDES_token_unsuspend
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_unsuspend {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenUnsuspendRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenUnsuspendRequest.CommentText", "Transactionsc confirmed as not fraudulent.");		map.set("TokenUnsuspendRequest.ReasonCode", "T");		map.set("TokenUnsuspendRequest.AuditInfo.UserId", "A1435477");		map.set("TokenUnsuspendRequest.AuditInfo.UserName", "John Smith");		map.set("TokenUnsuspendRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenUnsuspendRequest.AuditInfo.Phone", "5555551234");		TokenUnsuspend response = TokenUnsuspend.create(map);	out(response, "TokenUnsuspendResponse.Token.TokenUniqueReference"); //-->DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c		out(response, "TokenUnsuspendResponse.Token.CommentId"); //-->1234} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```




ReqUEST





| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenUnsuspendRequest



| objeto |Ver atributos filho | |TokenUnsuspendRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenUnsuspendRequest do CommentText



Comentário relacionado à suspensão.



Exemplo: cartão relatado transações fraudulentas.| String |



Preencha com o exemplo | |TokenUnsuspendRequest do ReasonCodeREQUIRED



A razão para a ação. Valores válidos: "F"-o portador reportou o dispositivo de token encontrado ou não roubado "T"-emissor ou titular de cartão confirmado nenhuma transação de token fraudulenta "Z"-outros.



Exemplo: F | String |



Preencha com o exemplo | |TokenUnsuspendRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenUnsuspendRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenUnsuspendRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenUnsuspendRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenUnsuspendRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenUnsuspendResponse



| objeto | Ver atributos filho | |TokenUnsuspendResponse. token



| objeto | Ver atributos filho | |TokenUnsuspendResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenUnsuspendResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Excluir token


Criar



Usado para excluir um token para que ele não pode iniciar quaisquer novas transações. Todas as autorizações para um token excluído serão recusadas. Um token excluído pode não ser retornado para um estado ativo.



Java
```
/**
 *
 * Script-Name: example_MDES_token_delete
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_delete {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   
```
o alias chave que você escolheu quando você criou a sua chave de produção InputStream é = FileInputStream novo ("caminho para o seu arquivo de chave privada. p12"); por exemplo,/Users/Yourname/Project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12 ApiConfig. SetAuthentication (OAuthAuthentication novo (consumerKey, é, keyalias, KeyPassword));   Você só precisa definir isso uma vez ApiConfig. setdebug (true);   Habilitar log de ApiConfig. setsandbox de fio http (true); Para produção: Use ApiConfig. setsandbox (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("TokenDeleteRequest. TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		MAP. Set ("TokenDeleteRequest. CommentText", "transações fraudulentas confirmadas.");		MAP. Set ("TokenDeleteRequest. ReasonCode", "T");		MAP. Set ("TokenDeleteRequest. AuditInfo. userid", "A1435477");		MAP. Set ("TokenDeleteRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenDeleteRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenDeleteRequest. AuditInfo. Phone", "5555551234");		TokenDelete Response = TokenDelete. Create (mapa);	out (resposta, "TokenDeleteResponse. token. TokenUniqueReference"); --> DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c out (resposta, "TokenDeleteResponse. token. commentId"); --> 1234} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenDeleteRequest



| objeto |Ver atributos filho | |TokenDeleteRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenDeleteRequest do CommentText



Comentário relacionado à suspensão.



Exemplo: cartão relatado transações fraudulentas.| String |



Preencha com o exemplo | |TokenDeleteRequest do ReasonCodeREQUIRED



A razão para a ação. Valores válidos: "L"-dispositivo de token confirmado "S" perdido "S"-dispositivo token confirmado roubado "F"-emissor ou titular de cartão confirmado transações token fraudulentas (obsoleto) "T"-emissor ou titular de cartão confirmou transações token fraudulenta "C"- Conta fechada "Z"-outros



Exemplo: C | String |



Preencha com o exemplo | |TokenDeleteRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenDeleteRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenDeleteRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenDeleteRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenDeleteRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenDeleteResponse



| objeto | Ver atributos filho | |TokenDeleteResponse. token



| objeto | Ver atributos filho | |TokenDeleteResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenDeleteResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Histórico de status do token


Criar



Usado para recuperar os status históricos e eventos de ciclo de vida para um token, como quando ele foi inicialmente ativado, posteriormente suspenso ou reiniciado e, finalmente, excluído.



Java
```
/**
 *
 * Script-Name: example_MDES_token_status_history
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_token_status_history {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenStatusHistoryRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenStatusHistoryRequest.AuditInfo.UserId", "A1435477");		map.set("TokenStatusHistoryRequest.AuditInfo.UserName", "John Smith");		map.set("TokenStatusHistoryRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenStatusHistoryRequest.AuditInfo.Phone", "5555551234");		TokenStatusHistory response = TokenStatusHistory.create(map);	out(response, "TokenStatusHistoryResponse.Statuses.Status[0].StatusCode"); //-->D		out(response, "TokenStatusHistoryResponse.Statuses.Status[0].StatusDescription"); //-->Deleted		out(response, "TokenStatusHistoryResponse.Statuses.Status[0].StatusDateTime"); //-->2014-12-16T13:04:35-06:00		out(response, "TokenStatusHistoryResponse.Statuses.Status[0].Initiator"); //-->C		out(response, "TokenStatusHistoryResponse.Statuses.Status[0].ReasonCode"); //-->L		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].StatusCode"); //-->A		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].StatusDescription"); //-->Active		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].StatusDateTime"); //-->2014-12-15T11:05:35-06:00		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].Initiator"); //-->I		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].ReasonCode"); //-->A		out(response, "TokenStatusHistoryResponse.Statuses.Status[1].AuditInfo.UserId"); //-->AI14
```
5530 out (resposta, "TokenStatusHistoryResponse. status. status [1]. AuditInfo. username "); --> John Smith out (resposta, "TokenStatusHistoryResponse. status. status [1]. AuditInfo. Organization"); --> qualquer banco fora (resposta, "TokenStatusHistoryResponse. status. status [1]. AuditInfo. Phone "); --> 6362205555 out (resposta, "TokenStatusHistoryResponse. status. status [2]. StatusCode "); --> S out (resposta, "TokenStatusHistoryResponse. status. status [2]. StatusDescription "); --> suspenso (resposta, "TokenStatusHistoryResponse. status. status [2]. StatusDateTime "); --> 2014-12-14T12:04:35-06:00 out (resposta, "TokenStatusHistoryResponse. status. status [2]. Iniciador "); --> i out (resposta, "TokenStatusHistoryResponse. status. status [2]. ReasonCode "); --> L out (resposta, "TokenStatusHistoryResponse. status. status [2]. AuditInfo. userid "); --> AI145530 out (resposta, "TokenStatusHistoryResponse. status. status [2]. AuditInfo. username "); --> John Smith out (resposta, "TokenStatusHistoryResponse. status. status [2]. AuditInfo. Organization"); --> qualquer banco fora (resposta, "TokenStatusHistoryResponse. status. status [2]. AuditInfo. Phone "); --> 6362205555 out (resposta, "TokenStatusHistoryResponse. status. status [3]. StatusCode "); --> out (resposta, "TokenStatusHistoryResponse. status. status [3]. StatusDescription "); --> Active out (resposta, "TokenStatusHistoryResponse. status. status [3]. StatusDateTime "); --> 2014-12-13T11:05:35-06:00 out (resposta, "TokenStatusHistoryResponse. status. status [3]. Iniciador "); --> i out (resposta, "TokenStatusHistoryResponse. status. status [3]. ReasonCode "); --> out (resposta, "TokenStatusHistoryResponse. status. status [3]. AuditInfo. userid "); --> AI145530 out (resposta, "TokenStatusHistoryResponse. status. status [3]. AuditInfo. username "); --> John Smith out (resposta, "TokenStatusHistoryResponse. status. status [3]. AuditInfo. Organization"); --> qualquer banco fora (resposta, "TokenStatusHistoryResponse. status. status [3]. AuditInfo. Phone "); --> 6362205555 out (resposta, "TokenStatusHistoryResponse. status. status [4]. StatusCode "); --> U out (resposta, "TokenStatusHistoryResponse. status. status [4]. StatusDescription "); --> não mapeado (resposta, "TokenStatusHistoryResponse. status. status [4]. StatusDateTime "); --> 2014-12-12T10:04:35-06:00 out (resposta, "TokenStatusHistoryResponse. status. status [4]. ReasonCode "); --> Z//este exemplo mostra looping através de TokenStatusHistoryResponse. status. status System. out. println ("Este exemplo mostra looping através de TokenStatusHistoryResponse. status. status");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("TokenStatusHistoryResponse. status. status")) {out (item, "StatusCode");			out (item, "StatusDescription");			out (item, "StatusDateTime");			out (item, "iniciador");			out (item, "ReasonCode");			out (item, "AuditInfo");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenStatusHistoryRequest



| objeto |Ver atributos filho | |TokenStatusHistoryRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenStatusHistoryRequest do AuditInfo



| objeto |Ver atributos filho | |TokenStatusHistoryRequest. AuditInfo. UserIdREQUIRED





ID de usuário (conforme atribuído pelo emissor/processador) do cliente seRvice representante que ativou a solicitação de API. String de até 50 caracteres.





Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenStatusHistoryRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenStatusHistoryRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenStatusHistoryRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenStatusHistoryResponse



| objeto | Ver atributos filho | |TokenStatusHistoryResponse. status



| objeto | Ver atributos filho | |TokenStatusHistoryResponse. status. status []



| array | Ver atributos filho | |TokenStatusHistoryResponse. status. status []. Statuscode



O status do token. Valores válidos: "U"-não mapeado. O token ainda não foi vinculado ao Pan da conta. O processo de tokenização é "em andamento"."A"-ativo. O token está vinculado ao Pan da conta e pode iniciar novas transações a serem autorizadas."S"-suspenso. O token está vinculado ao Pan da conta, mas não pode executar transações a pedido de um ou mais suspensórios."D"-excluído. O token é excluído logicamente, mas ainda está vinculado ao Pan da conta para fins de processamento de transações após autorização.



Exemplo: U | String | U | |TokenStatusHistoryResponse. status. status []. Statusdescription



Descrição do status atual.



Exemplo: não mapeado | String | Não mapeado | |TokenStatusHistoryResponse. status. status []. StatusDateTime



Data e hora em que o status foi atualizado. String, ISO 8691 formato-aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |TokenStatusHistoryResponse. status. status []. Iniciador



Partido que iniciou a atualização de status. Valores válidos: "I"-emissor."W"-solicitante de token (incluindo o provedor de carteira)."C"-cartão."P"-serviço de validação de PIN móvel."M"-serviço de validação de mudança de PIN móvel.



Exemplo: I | String | I | |TokenStatusHistoryResponse. status. status []. Comentárioid



Identificador do Comentário adicionado.  Campo condicional, somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: 1234 | String | 1234 | |TokenStatusHistoryResponse. status. status []. ReasonCode



Razão para a atualização de status.  Valores válidos: "A" – o titular do cartão foi autenticado com êxito usando um aplicativo móvel antes da ativação."C" – o titular do cartão com êxito autenticado com um agente de serviço ao cliente antes da ativação. (para ' token Activate ')."C"-conta fechada. (para ' excluir token ')."F" – o titular do cartão reportou token encontrado ou não roubado."L" – dispositivo de token relatado/confirmado perdido."S" – cartão relatado/confirmado dispositivo de token roubado."T" – emissor ou titular de cartão relatado fraudulento/então confirmado nenhuma transação de token fraudulenta."Z"-outros.



Exemplo: Z | String | Z | |TokenStatusHistoryResponse. status. status []. Auditinfo



| objeto | Ver atributos filho | |TokenStatusHistoryResponse. status. status []. AuditInfo do UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String | A1435477 | |TokenStatusHistoryResponse. status. status []. AuditInfo do UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String | John Smith | |TokenStatusHistoryResponse. status. status []. AuditInfo. OrganizationREQUIRED





Nome do emissor ou processador ao qual o cliente seRvice representante que ativou o pedido de API pertence. String de até 200 caracteres.





Exemplo: Solid Bank Inc | String | Solid Bank Inc | |TokenStatusHistoryResponse. status. status []. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String | 5555551234 |


### Comentários de token


Criar



Usado para recuperar todos os comentários associados a um token. Normalmente, a resposta inclui comentários criados anteriormente por representantes do serviço ao cliente do emissor detalhando informações adicionais sobre um determinado inquérito ou evento. Também pode haver comentários com avisos de fraude em potencial. Elas são criadas automaticamente pelo sistema MDES quando um solicitante de token indica uma solicitação de alto risco durante a digitalização.



Java
```
/**
 *
 * Script-Name: example_MDES_token_comments
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_token_comments {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenCommentsRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenCommentsRequest.AuditInfo.UserId", "A1435477");		map.set("TokenCommentsRequest.AuditInfo.UserName", "John Smith");		map.set("TokenCommentsRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenCommentsRequest.AuditInfo.Phone", "5555551234");		TokenComments response = TokenComments.create(map);	out(response, "TokenCommentsResponse.Comments.Comment[0].CommentId"); //-->1648		out(response, "TokenCommentsResponse.Comments.Comment[0].CommentText"); //-->Cardholder lost phone. Suspending device.		out(response, "TokenCommentsResponse.Comments.Comment[0].CommentDateTime"); //-->2015-01-21T18:04:35-06:00		out(response, "TokenCommentsResponse.Comments.Comment[0].AuditInfo.UserId"); //-->A14354774		out(response, "TokenCommentsResponse.Comments.Comment[0].AuditInfo.UserName"); //-->Jade Mark		out(response, "TokenCommentsResponse.Comments.Comment[0].AuditInfo.Organization"); //-->Any Bank		out(response, "TokenCommentsResponse.Comments.Comment[0].AuditInfo.Phone"); //-->5555558888		out(response, "TokenCommentsResponse.Comments.Comment[1].CommentId"); //-->1647		out(response, "TokenCommentsResponse.Comments.Comment[1].CommentText"); //-->Cardholder called to activate their digital card.		out(response, "TokenCommentsResponse.Comments.Comment[1].CommentDateTime"); //-->2015-01-19T11:02:25-06:00	
```
out (resposta, "TokenCommentsResponse. Comments. Comment [1]. AuditInfo. userid "); --> A14354773 out (resposta, "TokenCommentsResponse. Comments. Comment [1]. AuditInfo. username "); --> Tom Smith out (resposta, "TokenCommentsResponse. Comments. Comment [1]. AuditInfo. Organization"); --> qualquer banco fora (resposta, "TokenCommentsResponse. Comments. Comment [1]. AuditInfo. Phone "); --> 5555559999//este exemplo mostra looping através TokenCommentsResponse. Comments. Comment System. out. println ("Este exemplo mostra looping através TokenCommentsResponse. Comments. Comment");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("TokenCommentsResponse. Comments. Comment")) {out (item, "comentárioid");			out (item, "CommentText");			out (item, "CommentDateTime");			out (item, "AuditInfo");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenCommentsRequest



| objeto |Ver atributos filho | |TokenCommentsRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenCommentsRequest do AuditInfo



| objeto |Ver atributos filho | |TokenCommentsRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenCommentsRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenCommentsRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenCommentsRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenCommentsResponse



| objeto | Ver atributos filho | |TokenCommentsResponse. comentários



| objeto | Ver atributos filho | |TokenCommentsResponse. Comments. Comment []



| array | Ver atributos filho | |TokenCommentsResponse. Comments. Comment []. Comentárioid



Identificador para o comentário.



Exemplo: ABC123456 | String | ABC123456 | |TokenCommentsResponse. Comments. Comment []. CommentText



Texto de comentário.



Exemplo: o titular do cartão ligou para activiate sua placa digital.| String | O titular ligou para activiate o cartão digital. ||TokenCommentsResponse. Comments. Comment []. CommentDateTime



Data e hora em que o comentário foi atualizado. Formato-aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |TokenCommentsResponse. Comments. Comment []. Auditinfo



| objeto | Ver atributos filho | |TokenCommentsResponse. Comments. Comment []. AuditInfo do UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String | A1435477 | |TokenCommentsResponse. Comments. Comment []. AuditInfo do UserNameREQUIRED





Nome de usuário do representante de atendimento ao cliente que acionoua solicitação de API. String de até 200 caracteres.





Exemplo: John Smith | String | John Smith | |TokenCommentsResponse. Comments. Comment []. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String | Solid Bank Inc | |TokenCommentsResponse. Comments. Comment []. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String | 5555551234 |


### Transações


Criar



Usado para recuperar transações executadas por um token. Ele só retorna transações executadas nos últimos 30 dias, para ajudar a identificar um token específico ou para identificar uma transação recente específica. Ele não se destina a fornecer o histórico completo de transações de um token ou de uma conta Pan.



Java
```
/**
 *
 * Script-Name: example_MDES_transactions
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_transactions {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TransactionsRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TransactionsRequest.AuditInfo.UserId", "A1435477");		map.set("TransactionsRequest.AuditInfo.UserName", "John Smith");		map.set("TransactionsRequest.AuditInfo.Organization", "Any Bank");		map.set("TransactionsRequest.AuditInfo.Phone", "5555551234");		Transactions response = Transactions.create(map);	out(response, "TransactionsResponse.Transactions.Transaction[0].CurrencyCode"); //-->USD		out(response, "TransactionsResponse.Transactions.Transaction[0].TransactionAmount"); //-->123.45		out(response, "TransactionsResponse.Transactions.Transaction[0].TransactionTypeCode"); //-->PURCH		out(response, "TransactionsResponse.Transactions.Transaction[0].TransactionTypeDescription"); //-->Purchase		out(response, "TransactionsResponse.Transactions.Transaction[0].TransactionStatusCode"); //-->AUTH		out(response, "TransactionsResponse.Transactions.Transaction[0].MerchantName"); //-->FOODMART		out(response, "TransactionsResponse.Transactions.Transaction[0].MerchantCategoryCode"); //-->1234		out(response, "TransactionsResponse.Transactions.Transaction[0].MerchantCategoryDescription"); //-->GROCERY STORES, SUPERMARKETS		out(response, "TransactionsResponse.Transactions.Transaction[0].POSEntryMode"); //-->90		out(respons
```
e, "TransactionsResponse. Transactions. Transaction [1]. CurrencyCode "); --> USD out (resposta, "TransactionsResponse. Transactions. Transaction [1]. TransactionAmount "); --> 29.47 out (resposta, "TransactionsResponse. Transactions. Transaction [1]. TransactionTypeCode "); --> PURCB out (resposta, "TransactionsResponse. Transactions. Transaction [1]. TransactionTypeDescription "); --> compra com cashback out (resposta, "TransactionsResponse. Transactions. Transaction [1]. TransactionStatusCode "); --> comp out (resposta, "TransactionsResponse. Transactions. Transaction [1]. Comerciantename "); --> RXMART out (resposta, "TransactionsResponse. Transactions. Transaction [1]. MerchantCategoryCode "); --> 5678 out (resposta, "TransactionsResponse. Transactions. Transaction [1]. MerchantCategoryDescription "); --> lojas de droga, farmácias out (resposta, "TransactionsResponse. Transactions. Transaction [1]. POSEntryMode "); --> 91 out (resposta, "TransactionsResponse. Transactions. Transaction [2]. CurrencyCode "); --> USD out (resposta, "TransactionsResponse. Transactions. Transaction [2]. TransactionAmount "); -->-16,30 out (resposta, "TransactionsResponse. Transactions. Transaction [2]. TransactionTypeCode "); --> REFND out (resposta, "TransactionsResponse. Transactions. Transaction [2]. TransactionTypeDescription "); --> reembolso (resposta, "TransactionsResponse. Transactions. Transaction [2]. TransactionStatusCode "); --> comp out (resposta, "TransactionsResponse. Transactions. Transaction [2]. Comerciantename "); --> automart out (resposta, "TransactionsResponse. Transactions. Transaction [2]. MerchantCategoryCode "); --> 9012 out (resposta, "TransactionsResponse. Transactions. Transaction [2]. MerchantCategoryDescription "); --> peças automotivas, lojas de acessórios (resposta, "TransactionsResponse. Transactions. Transaction [2]. POSEntryMode "); --> 07 out (resposta, "TransactionsResponse. Transactions. Transaction [3]. CurrencyCode "); --> USD out (resposta, "TransactionsResponse. Transactions. Transaction [3]. TransactionAmount "); --> 41.89 out (resposta, "TransactionsResponse. Transactions. Transaction [3]. TransactionTypeCode "); --> AFD out (resposta, "TransactionsResponse. Transactions. Transaction [3]. TransactionTypeDescription "); --> comprar pre-auth AFD out (resposta, "TransactionsResponse. Transactions. Transaction [3]. TransactionStatusCode "); --> PAUTC out (resposta, "TransactionsResponse. Transactions. Transaction [3]. Comerciantename "); --> GASMART out (resposta, "TransactionsResponse. Transactions. Transaction [3]. MerchantCategoryCode "); --> 3456 out (resposta, "TransactionsResponse. Transactions. Transaction [3]. MerchantCategoryDescription "); --> distribuidor de combustível, automatizado (resposta, "TransactionsResponse. Transactions. Transaction [3]. POSEntryMode "); --> 90//este exemplo mostra looping através de TransactionsResponse. Transactions. Transaction System. out. println ("Este exemplo mostra looping através de TransactionsResponse. Transactions. Transaction");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("TransactionsResponse. Transactions. Transaction")) {out (item, "CurrencyCode");			out (item, "TransactionAmount");			out (item, "TransactionTypeCode");			out (item, "TransactionTypeDescription");			out (item, "TransactionStatusCode");			out (item, "comerciantename");			out (item, "MerchantCategoryCode");			out (item, "MerchantCategoryDescription");			out (item, "POSEntryMode");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação





| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TransactionsRequeSt





| objeto |Ver atributos filho | |TransactionsRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TransactionsRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TransactionsRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TransactionsRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TransactionsRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TransactionsRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TransactionsResponse



| objeto | Ver atributos filho | |TransactionsResponse. Transactions



| objeto | Ver atributos filho | |TransactionsResponse. Transactions. Transaction []



| array | Ver atributos filho | |TransactionsResponse. Transactions. Transaction []. TransactionDateTime



Data e hora em que o comentário foi atualizado. String, aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 | |TransactionsResponse. Transactions. Transaction []. CurrencyCode



Código de moeda ISO-4217 (código de moeda alfabética de 3 letras).



Exemplo: USD | String | USD | |TransactionsResponse. Transactions. Transaction []. TransactionAmount



Quantidade da transação formatada com casas decimais.



Exemplo: 123,45 | String | 123,45 | |TransactionsResponse. Transactions. Transaction []. TransactionTypeCode



Tipo de transação. Valores válidos: "PURCH" = compra "PURCB" = compra com cashback "REFND" = restituição "AFD" = compra pre-auth AFD "CLRRF" = compensação de reembolso "NAFD" = compra pre-auth não-AFD.



Exemplo: PURCH | String | PURCH | |TransactionsResponse. Transactions. Transaction []. TransactionTypeDescription



Descrição do tipo de transação.



Exemplo: compra | String | Compra | |TransactionsResponse. Transactions. Transaction []. TransactionStatusCode



Status da transação. Valores válidos: "auth" = "comp" autorizado = concluído "DCLN" = recusado "PAUTH" = pré-autorizado "PAUTC" = pré-autorização concluída "PAUTD" = pre-autorização recusada "REFND" = reembolsado



Exemplo: auth | String | AUTH | |TransactionsResponse. Transactions. Transaction []. Comerciantename



Nome do comerciante. Campo condicional. Quando disponível, ele deve ser incluído na resposta.



Exemplo: FoodMart | String | FoodMart | |TransactionsResponse. Transactions. Transaction []. MerchantCategoryCode



Categoria mercante do comerciante. Campo condicional. Quando disponível, ele deve ser incluído na resposta.



Exemplo: 1234 | String | 1234 | |TransactionsResponse. Transactions. Transaction []. MerchantCategoryDescription



Descrição da categoria comerciante.



Exemplo: mercearia, supermercados | String | Mercearia, supermercados | |TransactionsResponse. Transactions. Transaction []. POSEntryMode





Indica o modo pelo qual os dados de transações foram coletados no comerciante. Campo condicional. Quando disponível, ele deve ser incluído na resposta.  Valores válidos: "07"-contato M/chip Transaction "09"-pagamento remoto seguro digital contendo dados EMV "81"-pagamento remoto seguro digital contendo dados UCAF ou CAF "82"-entrada de CAF-Pan auto via servidor"90"-dados dinâmicos da tira magnética "91"-listra magnética contactless





Exemplo: 90 | String | 90 |


### Métodos de ativação de token


Criar



Usado para recuperar os métodos de ativação disponíveis para um token que está aguardando ativação. Os métodos de ativação são os meios pelos quais um titular de cartão pode completar a autenticação do titular com o emissor além do escopo do MDES. É possível que não existam métodos de ativação para um token quando um emissor não forneceu nenhuma informação específica do titular de cartão com a resposta de mensagem de rede de pre-digitalização da solicitação de autorização de tokenização (tar).



Java
```
/**
 *
 * Script-Name: example_MDES_token_activation_methods
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;
import java.util.List;
import java.util.Map;

public class example_MDES_token_activation_methods {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenActivationMethodsRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenActivationMethodsRequest.AuditInfo.UserId", "A1435477");		map.set("TokenActivationMethodsRequest.AuditInfo.UserName", "John Smith");		map.set("TokenActivationMethodsRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenActivationMethodsRequest.AuditInfo.Phone", "5555551234");		TokenActivationMethods response = TokenActivationMethods.create(map);	out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[0].ActivationMethodType"); //-->EMA		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[0].ActivationMethodValue"); //-->AXXXXXXD@mc.com		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[0].ActivationMethodId"); //-->123123122		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[0].ResendIndicator"); //-->FALSE		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[1].ActivationMethodType"); //-->CLC		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[1].ActivationMethodValue"); //-->(555)123-4567		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[1].ActivationMethodId"); //-->123123123		out(response, "TokenActivationMethodsResponse.ActivationMethods.ActivationMethod[1].ResendIndicator"); //-->FALSE		// This sample shows looping through TokenActivationMethodsResponse.ActivationMethods.ActivationMethod		System.out.println("This sample shows looping through TokenActivationMethodsRes
```
a ponse. ActivationMethods. ActivationMethod ");		para (MAP < String, Object > item: (lista < MAP < String, Object > >) Response. Get ("TokenActivationMethodsResponse. ActivationMethods. ActivationMethod")) {out (item, "ActivationMethodType");			out (item, "ActivationMethodValue");			out (item, "ActivationMethodId");			out (item, "ResendIndicator");		}} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenActivationMethodsRequest



| objeto |Ver atributos filho | |TokenActivationMethodsRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenActivationMethodsRequest do AuditInfo



| objeto |Ver atributos filho | |TokenActivationMethodsRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenActivationMethodsRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenActivationMethodsRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenActivationMethodsRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenActivationMethodsResponse



| objeto | Ver atributos filho | |TokenActivationMethodsResponse do ActivationMethods



| objeto | Ver atributos filho | |TokenActivationMethodsResponse. ActivationMethods. ActivationMethod []



| array | Ver atributos filho | |TokenActivationMethodsResponse. ActivationMethods. ActivationMethod []. ActivationMethodType



Tipo de método de ativação. Valores válidos: "SMS"-código de ativação enviado em mensagem de texto para o número de telefone celular mascarado "EMA"-código de ativação enviado em e-mail para o endereço de e-mail mascarado "ACC"-cartão para chamar o número de telefone automatizado Call Center "CLC"-cartão para chamar Call Center número de telefone "Web – Site "BAP" – Mobile Application "OBC" – código de ativação falado por meio de chamada para o cartão no número de telefone de chamada de voz mascarada.



Exemplo: CIC | String | CIC | |TokenActivationMethodsResponse. ActivationMethods. ActivationMethod []. ActivationMethodValue



Método de ativação detalhes valor.



Exemplo: 555-123-4567 | String | 555-123-4567 | |TokenActivationMethodsResponse. ActivationMethods. ActivationMethod []. ActivationMethodId



Identificador exclusivo do método de ativação.



Exemplo: 123123122 | String | 123123122 | |TokenActivationMethodsResponse. ActivationMethods. ActivationMethod []. ResendIndicator



Se o método de ativação pode ser usado para re-enviar um código de ativação. Os valores válidos são true e false.



Exemplo: false | String | false |


### Código de ativação do token reenviar


Criar





Usado para acionar o processo de geração e envio de um novo código de ativação (para um token específico) para o titular do cartão através do método de ativação solicitada. Quando o sucessosful, um novo código de ativação data de expiração período de tempo começará e um novo código de ativação será enviado para o emissor usando a mensagem de rede de pre-digitalização do código de ativação (ACN). Ele só pode ser usado para fazer isso para métodos de ativação que envolvem a distribuição externa de um código de ativação para o titular do cartão. Por exemplo, via e-mail ou SMS. Ele não pode ser usado para enviar um novo código de ativação através do "aplicativo móvel" método de ativação, por exemplo. Um novo código de ativação pode ser enviado mesmo se o código anterior não expirou. Um novo código de ativação também pode ser enviado mesmo depois que o código anterior expirou; no entanto, só pode ser feito até 30 dias após o token foi criado (o número de dias está sujeito a alteração a critério da Mastercard).





Java
```
/**
 *
 * Script-Name: example_MDES_token_resend_activation_code
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_resend_activation_code {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("TokenResendActivationCodeRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("TokenResendActivationCodeRequest.ActivationMethodId", "123123122");		map.set("TokenResendActivationCodeRequest.AuditInfo.UserId", "A1435477");		map.set("TokenResendActivationCodeRequest.AuditInfo.UserName", "John Smith");		map.set("TokenResendActivationCodeRequest.AuditInfo.Organization", "Any Bank");		map.set("TokenResendActivationCodeRequest.AuditInfo.Phone", "5555551234");		TokenResendActivationCode response = TokenResendActivationCode.create(map);	out(response, "TokenResendActivationCodeResponse.Token.TokenUniqueReference"); //-->DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenResendActivationCodeRequest



| objeto |Ver atributos filho | |TokenResendActivationCodeRequest do TokenUniqueReferenceREQUIRED





Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token fosão a duração de sua vida. Comprimento-48 caracteres





Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenResendActivationCodeRequest do ActivationMethodIdREQUIRED



Identificador do método de ativação.



Exemplo: 123123122 | String |



Preencha com o exemplo | |TokenResendActivationCodeRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenResendActivationCodeRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenResendActivationCodeRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenResendActivationCodeRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenResendActivationCodeRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenResendActivationCodeResponse



| objeto | Ver atributos filho | |TokenResendActivationCodeResponse. token



| objeto | Ver atributos filho | |TokenResendActivationCodeResponse. token. TokenUniqueReference



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c |


### Pino móvel Reset token


Criar



Usado para solicitar que o pino móvel para um token de pagamento baseado em nuvem MasterCard em uma única carteira do emissor é redefinido. A solicitação é passada para o sistema de gerenciamento de credenciais para processamento. Quando o pino móvel é um pino de nível de token (em oposição a um pino de nível de carteira), o titular do cartão deve escolher um novo pino dentro de 10 minutos de uma ação Redefinir PIN móvel. Caso contrário, o reset precisará ser re-solicitada.



Java
```
/**
 *
 * Script-Name: example_MDES_token_reset_mobilepin
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_token_reset_mobilepin {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbo
```
x (false);	ApiConfig. setambiente (Environment. Sandbox);Tente {RequestMap MAP = novo RequestMap ();		MAP. Set ("TokenResetMobilePinRequest. TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		MAP. Set ("TokenResetMobilePinRequest. CommentText", "identidade de titular de cartão confirmada.");		MAP. Set ("TokenResetMobilePinRequest. ReasonCode", "N");		MAP. Set ("TokenResetMobilePinRequest. AuditInfo. userid", "A1435477");		MAP. Set ("TokenResetMobilePinRequest. AuditInfo. username", "John Smith");		MAP. Set ("TokenResetMobilePinRequest. AuditInfo. Organization", "qualquer banco");		MAP. Set ("TokenResetMobilePinRequest. AuditInfo. Phone", "5555551234");		TokenResetMobilePIN Response = TokenResetMobilePIN. Create (mapa);	out (resposta, "TokenResetMobilePinResponse. token. TokenUniqueReference"); --> DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c out (resposta, "TokenResetMobilePinResponse. token. commentId"); --> 2356} catch (ApiException e) {Err ("HttpStatus:" + e. getHttpStatus ());		Err ("mensagem:" + e. getMessage ());		Err ("ReasonCode:" + e. getReasonCode ());		Err ("fonte:" + e. GetSource ());}}public static void out (resposta SmartMap, chave String) {System. out. println (Key + "-->" + resposta. obter (chave));} public static void out (mapa < String, Object > Map, chave de cadeia) {System. out. println (chave + "--->" + Map. Get (chave));} vazio público estático Err (mensagem de cadeia de caracteres) {System. err. println (Message);}}

Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||TokenResetMobilePinRequest



| objeto |Ver atributos filho | |TokenResetMobilePinRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |TokenResetMobilePinRequest do CommentText



Comentário relacionado à suspensão.



Exemplo: cartão relatado transações fraudulentas.| String |



Preencha com o exemplo | |TokenResetMobilePinRequest do ReasonCodeREQUIRED



A razão para a ação. Valores válidos: "N"-cartão solicitado novo PIN móvel "R"-Mobile PIN try violação contrária



Exemplo: N | String |



Preencha com o exemplo | |TokenResetMobilePinRequest do AuditInfoREQUIRED



| objeto |Ver atributos filho | |TokenResetMobilePinRequest. AuditInfo. UserIdREQUIRED



ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |TokenResetMobilePinRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |TokenResetMobilePinRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |TokenResetMobilePinRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||TokenResetMobilePinResponse



| objeto | Ver atributos filho | |TokenResetMobilePinResponse. token



| objeto | Ver atributos filho | |TokenResetMobilePinResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |TokenResetMobilePinResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.





Exemplo:ABC123456 | String | ABC123456 |




### Atualizar token Assurance


Criar



Usado depois que um emissor executou a autenticação de titular de cartão adicional para indicar um nível aumentado de garantia de token. Ele só será aplicado a tokens que realmente têm um nível de garantia de token, e aqueles que estão em estado ativo ou suspenso.



Java
```
/**
 *
 * Script-Name: example_MDES_update_token_assurance
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_update_token_assurance {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();		map.set("UpdateTokenAssuranceRequest.TokenUniqueReference", "DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c");		map.set("UpdateTokenAssuranceRequest.CommentText", "Updating assurance.");		map.set("UpdateTokenAssuranceRequest.AuditInfo.UserId", "A1435477");		map.set("UpdateTokenAssuranceRequest.AuditInfo.UserName", "John Smith");		map.set("UpdateTokenAssuranceRequest.AuditInfo.Organization", "Any Bank");		map.set("UpdateTokenAssuranceRequest.AuditInfo.Phone", "5555551234");		UpdateTokenAssurance response = UpdateTokenAssurance.create(map);	out(response, "UpdateTokenAssuranceResponse.Token.TokenUniqueReference"); //-->DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c		out(response, "UpdateTokenAssuranceResponse.Token.CommentId"); //-->2356} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<String,Object> map, String key) {	System.out.println(key+"--->"+map.get(key));}
public static void err(String message) {	System.err.println(message);}
}

```


Solicitação



| Parâmetro | Tipo | Experiência com um valor | | --- | --- | --- ||UpdateTokenAssuranceRequest



| objeto |Ver atributos filho | |UpdateTokenAssuranceRequest do TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String |



Preencha com o exemplo | |UpdateTokenAssuranceRequest do CommentText



Comentário relacionado à atualização.



Exemplo: cartão e conta verificado.| String |



Preencha com o exemplo | |UpdateTokenAssuranceRequest do AuditInfoREQUIRED





| objeto |Ver atributos filho | |UpdateTokenAssuranceRequest. AuditInfo. UserIdREQUIRED





ID de usuário (conforme atribuído pelo emissor/processador) do representante do serviço ao cliente que ativou a solicitação da API. String de até 50 caracteres.



Exemplo: A1435477 | String |



Preencha com o exemplo | |UpdateTokenAssuranceRequest. AuditInfo. UserNameREQUIRED



Nome de usuário do representante de atendimento ao cliente que ativou a solicitação de API. String de até 200 caracteres.



Exemplo: John Smith | String |



Preencha com o exemplo | |UpdateTokenAssuranceRequest. AuditInfo. OrganizationREQUIRED



Nome do emissor ou processador ao qual o representante do serviço ao cliente que acionou a solicitação de API pertence. String de até 200 caracteres.



Exemplo: Solid Bank Inc | String |



Preencha com o exemplo | |UpdateTokenAssuranceRequest. AuditInfo. Phone



Número de telefone do representante de atendimento ao cliente que ativou a solicitação de API. Cadeia de até 20 caracteres.



Exemplo: 5555551234 | String |



Preencha com o exemplo | | Redefinir valores | Enviar este pedido |


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||UpdateTokenAssuranceResponse



| objeto | Ver atributos filho | |UpdateTokenAssuranceResponse. token



| objeto | Ver atributos filho | |UpdateTokenAssuranceResponse. token. TokenUniqueReferenceREQUIRED



Uma referência exclusiva atribuída após a alocação de um token usado para identificar o token para a duração de sua vida útil. Comprimento-48 caracteres



Exemplo: DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | String | DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c | |UpdateTokenAssuranceResponse. token. commentId



Identificador do Comentário adicionado. Somente presente quando o texto do comentário foi fornecido na solicitação.



Exemplo: ABC123456 | String | ABC123456 |


### Status do sistema


Consulta



Retorna o status geral do sistema do serviço de capacitação digital MasterCard.



Java
```
/**
 *
 * Script-Name: example_MDES_system_status
 */

import com.mastercard.api.core.ApiConfig;
import com.mastercard.api.core.exception.*;
import com.mastercard.api.core.model.*;
import com.mastercard.api.core.model.map.*;
import com.mastercard.api.core.security.oauth.OAuthAuthentication;
import java.io.*;
import com.mastercard.api.MDEScustomerservice.*;

public class example_MDES_system_status {
public static void main(String[] args) throws Exception {String consumerKey = "your consumer key";   // You should copy this from "My Keys" on your project page e.g. UTfbhDCSeNYvJpLL5l028sWL9it739PYh6LU5lZja15xcRpY!fd209e6c579dc9d7be52da93d35ae6b6c167c174690b72fa	String keyAlias = "keyalias";   // For production: change this to the key alias you chose when you created your production key	String keyPassword = "keystorepassword";   // For production: change this to the key alias you chose when you created your production key	InputStream is = new FileInputStream("path to your .p12 private key file"); // e.g. /Users/yourname/project/sandbox.p12 | C:\Users\yourname\project\sandbox.p12	ApiConfig.setAuthentication(new OAuthAuthentication(consumerKey, is, keyAlias, keyPassword));   // You only need to set this once	ApiConfig.setDebug(true);   // Enable http wire logging	ApiConfig.setSandbox(true); // For production: use ApiConfig.setSandbox(false);	//ApiConfig.setEnvironment(Environment.SANDBOX);try {		RequestMap map = new RequestMap();	SystemStatus response = SystemStatus.query(map);		out(response, "SystemStatusResponse.CommentText"); //-->System is fully operational.} catch (ApiException e) {		err("HttpStatus: "+e.getHttpStatus());		err("Message: "+e.getMessage());		err("ReasonCode: "+e.getReasonCode());		err("Source: "+e.getSource());	}}
public static void out(SmartMap response, String key) {	System.out.println(key+"-->"+response.get(key));}
public static void out(Map<
```
String, Object > Map, chave de cadeia de caracteres) {System. out. println (chave + "--->" + Map. Get (chave));} public static void Err (cadeia de caracteres) {System. err. println (Message);}}

Solicitação



Esta solicitação não tem parâmetros.



Enviar este pedido


- Falhou



Ocultar resposta


* * *

```


```


Referência de resposta



| Parâmetro | Tipo | Exemplo | | --- | --- | --- ||SystemStatusResponse



| objeto | Ver atributos filho | |SystemStatusResponse do CommentText



Comentário sobre o status do sistema.



Exemplo: o serviço de capacitação digital MasterCard está totalmente operacional | String | O serviço de capacitação digital MasterCard está totalmente operacional | |SystemStatusResponse do LastStatusDateTime



Data e hora em que o status do sistema foi atualizado pela última vez. Formato-aaaa-mm-ddThh: mm: ssTZD.



Exemplo: 2015-01-21T00:04:35.000 + 0000 | String | 2015-01-21T00:04:35.000 + 0000 |


## Exemplo XML

* * *


Nota: MTF e ambientes de produção compartilham a mesma chave.


### Busca


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/Search



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/Search



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/Search



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<SearchRequest>
    <AccountPan>5412345678901234</AccountPan>
    <ExcludeDeletedIndicator>false</ExcludeDeletedIndicator>
    <AuditInfo>
       <UserId>A1435477</UserId>
       <UserName>John Smith</UserName>
       <Organization>Any Bank</Organization>
       <Phone>5555551234</Phone>
    </AuditInfo>
</SearchRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<SearchResponse>
  <Accounts>
    <Account>
      <AccountPanSuffix>1234</AccountPanSuffix>
      <ExpirationDate>1215</ExpirationDate>
      <Tokens>
        <Token>
          <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
          <PrimaryAccountNumberUniqueReference>FWSPMC0000000004793dac803f190a4dca4bad33c90a11d31</PrimaryAccountNumberUniqueReference>
          <TokenSuffix>7890</TokenSuffix>
          <ExpirationDate>1016</ExpirationDate>
          <DigitizationRequestDateTime>2015-01-20T18:04:35-06:00</DigitizationRequestDateTime>
          <TokenActivatedDateTime>2015-01-20T18:04:35-06:00</TokenActivatedDateTime>
          <FinalTokenizationDecision>A</FinalTokenizationDecision>
          <ActivationCodeExpirationDateTime>2015-01-20T18:04:35-06:00</ActivationCodeExpirationDateTime>
          <CorrelationId>98765432101234</CorrelationId>
          <CurrentStatusCode>A</CurrentStatusCode>
          <CurrentStatusDescription>Active</CurrentStatusDescription>
          <CurrentStatusDateTime>2015-01-20T18:04:35-06:00</CurrentStatusDateTime>
          <ProvisioningStatusCode>S</ProvisioningStatusCode>
          <ProvisioningStatusDescription>Provisioning successful</ProvisioningStatusDescription>
          <TokenRequestorId>00212345678</TokenRequestorId>
          <TokenRequestorName>Wallet Provider 103</TokenRequestorName>
          <WalletId>123</WalletId>
          <PaymentAppInstanceId>645b532a245e4723d7a9c4f62b24f24a24ba98e27d43e34e</PaymentAppInstanceId>
          <TokenType>S</TokenType>
          
```
< LastCommentId > ABC123456 </LastCommentId > < device > < DeviceID > 6b24f24a24ba98e27d43e345b532a245e4723d7a9c4f624e93452c92de9357a5 </DeviceID > < DeviceName > telefone John </DeviceName > < DeviceTyp e > 09 </DeviceType > < SecureElementId > 92de9357a535b2c21a3566e446f43c532a46b54c46 </SecureElementId > </device > < StorageTechnology > S </StorageTechnology > </token > </tokens > </ACC OUNT > </accounts > </SearchResponse >
### Ativar token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/Activate



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/Activate



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/Activate



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenActivateRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
   <CommentText>Confirmed cardholder identity.</CommentText>
   <ReasonCode>C</ReasonCode>
   <AuditInfo>
      <UserId>A1435477</UserId>
      <UserName>John Smith</UserName>
      <Organization>Any Bank</Organization>
      <Phone>555 1234</Phone>
   </AuditInfo>
</TokenActivateRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenActivateResponse>
   <Token>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
      <CommentId>1234</CommentId>
   </Token>
</TokenActivateResponse>

```

### Atualização de token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/Update



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/Update



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/Update



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenUpdateRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
 <CurrentAccountPan></CurrentAccountPan>
 <NewAccountPan>5412345678908888</NewAccountPan>
 <ExpirationDate>1215</ExpirationDate>
 <AccountPanSequenceNumber>1</AccountPanSequenceNumber>
 <IssuerProductConfigurationId></IssuerProductConfigurationId>
 <UpdateWalletProviderIndicator></UpdateWalletProviderIndicator>
 <CommentText>Cardholder has a new Account Pan.</CommentText>
 <AuditInfo>
   <UserId>A1435477</UserId>
   <UserName>John Smith</UserName>
   <Organization>Any Bank</Organization>
   <Phone>555 1234</Phone>
 </AuditInfo>
</TokenUpdateRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download





![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)/>





Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenUpdateResponse>
  <Tokens>
   <Token>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
     <CommentId>2345</CommentId>
   </Token>
  </Tokens>
</TokenUpdateResponse>

```

### Suspender token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/Suspend



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/Suspend



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/Suspend



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenSuspendRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
   <CommentText>Cardholder reported fraudulent transactions</CommentText>
   <ReasonCode>T</ReasonCode>
   <AuditInfo>
      <UserId>A1435477</UserId>
      <UserName>John Smith</UserName>
      <Organization>Any Bank</Organization>
      <Phone>555 1234</Phone>
   </AuditInfo>
</TokenSuspendRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenSuspendResponse>
   <Token>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
      <CommentId>1234</CommentId>
   </Token>
</TokenSuspendResponse>

```

### Não suspender token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/unsuspend



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/unsuspend



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/unsuspend



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenUnsuspendRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
   <CommentText>Cardholder found his mobile phone</CommentText>
   <ReasonCode>F</ReasonCode>
   <AuditInfo>
      <UserId>A14354773</UserId>
      <UserName>John Smith</UserName>
      <Organization>Any Bank</Organization>
      <Phone>555 1234</Phone>
   </AuditInfo>
</TokenUnsuspendRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenUnsuspendResponse>
   <Token>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
      <CommentId>1234</CommentId>
   </Token>
</TokenUnsuspendResponse>

```

### Excluir token


**URL de produção**




>

https://API.MasterCard.com/MDES/csapi/v2/token/Delete



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/Delete



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/Delete



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenDeleteRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a112bc</TokenUniqueReference>
 <CommentText>Phone is lost.</CommentText>
 <ReasonCode>L</ReasonCode>
 <AuditInfo>
  <UserId>A1435477</UserId>
  <UserName>John Smith</UserName>
  <Organization>Any Bank</Organization>
  <Phone>555 1234</Phone>
 </AuditInfo>
</TokenDeleteRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenDeleteResponse>
 <Token>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a112bc</TokenUniqueReference>
  <CommentId>2345</CommentId>
 </Token>
</ TokenDeleteResponse>

```

### Histórico de status do token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/statushistory



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/statushistory



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/statushistory



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenStatusHistoryRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
 <AuditInfo>
  <UserId>A14354773</UserId>
  <UserName>John Smith</UserName>
  <Organization>Any Bank</Organization>
  <Phone>555 1234</Phone>
 </AuditInfo>
</TokenStatusHistoryRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenStatusHistoryResponse>
   <Statuses>
      <Status>
         <StatusCode>D</StatusCode>
         <StatusDescription>Deleted</StatusDescription>
         <StatusDateTime>2014-12-16T13:04:35-06:00</StatusDateTime>
         <Initiator>C</Initiator>
         <ReasonCode>L</ReasonCode>
      </Status>
      <Status>
         <StatusCode>A</StatusCode>
         <StatusDescription>Active</StatusDescription>
         <StatusDateTime>2014-12-15T11:05:35-06:00</StatusDateTime>
         <Initiator>I</Initiator>
         <ReasonCode>A</ReasonCode>
         <AuditInfo>
            <UserId>AI145530</UserId>
            <UserName>John Smith</UserName>
            <Organization>Any Bank</Organization>
            <Phone>6362205555</Phone>
         </AuditInfo>
      </Status>
   </Statuses>
</TokenSta
```
tusHistoryResponse >
### Comentários de token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/Comments



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/Comments



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/Comments



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenCommentsRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
 <AuditInfo>
    <UserId>A1435477</UserId>
    <UserName>John Smith</UserName>
    <Organization>Any Bank</Organization>
    <Phone>5555551234</Phone>
 </AuditInfo>
</TokenCommentsRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenCommentsResponse>
  <Comments>
     <Comment>
      <CommentId>1648</CommentId>
      <CommentText>Cardholder lost phone. Suspending device.</CommentText>
      <CommentDateTime>2015-01-21T18:04:35-06:00</CommentDateTime>
      <AuditInfo>
        <UserId>A14354774</UserId>
        <UserName>Jade Mark</UserName>
        <Organization>Any Bank</Organization>
        <Phone>5555558888</Phone>
      </AuditInfo>
    </Comment>   
    <Comment>
      <CommentId>1647</CommentId>
      <CommentText>Cardholder called to activate their digital card.</CommentText>
      <CommentDateTime>2015-01-19T11:02:25-06:00</CommentDateTime>
      <AuditInfo>
        <UserId>A14354773</UserId>
        <UserName>Tom Smith</UserName>
        <Organization>Any Bank</Organization>
        <Phone>5555559999</Phone>
      </AuditInfo>
    </Comment>
  </Comments>
</TokenCommentsResponse>

```

### Transações


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/Transactions



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/Transactions



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/Transactions



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TransactionsRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
 <AuditInfo>
    <UserId>A1435477</UserId>
    <UserName>John Smith</UserName>
    <Organization>Any Bank</Organization>
    <Phone>5555551234</Phone>
 </AuditInfo>
</TransactionsRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TransactionsResponse>
   <Transactions>
      <Transaction>
         <TransactionDateTime>2015-05-12T22:41:52-05:00&
```
lt;/TransactionDateTime> < CurrencyCode > USD </CurrencyCode > < TransactionAmount > 123.45 </TransactionAmount > < TransactionTypeCode > PURCH </TransactionTypeCode > < TransactionTypeDescription > Compra </TransactionTypeDescription > < TransactionStatusCode > Auth </TransactionStatusCode > < comerciantename > FOODMART </comerciantename > < MerchantCategoryCode > 1234 </MerchantCategoryCode > < MerchantCategoryDescription > lojas de supermercado, supermercados </MerchantCategoryDescription > < POSEntryMode > 90 </POSEntryMode > </Transaction > < Transaction > < TransactionDateTime > 2015-05-11T22 : 41:52-05:00 </TransactionDateTime > < CurrencyCode > USD </CurrencyCode > < TransactionAmount > 29.47 </TransactionAmount > < TransactionTypeCode > PURCB </TransactionTypeCode > < TransactionTypeDescription > compra com cashback </TransactionTypeDescription > < TransactionStatusCode > comp </TransactionStatusCode > < merchantname > RXMART </merchantname > < MerchantCategoryCode > 5678 </MerchantCategoryCode > < MerchantCategoryDescription > lojas de medicamentos, farmácias </MerchantCategoryDescription > < POSEntryMode > 91 </POSEntryMode > </Transaction > </Transactions > </ TransactionsResponse >
### Métodos de ativação de token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/activationmethods



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/activationmethods



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/activationmethods



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenActivationMethodsRequest>
 <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
 <AuditInfo>
    <UserId>A1435477</UserId>
    <UserName>John Smith</UserName>
    <Organization>Any Bank</Organization>
    <Phone>5555551234</Phone>
 </AuditInfo>
</TokenActivationMethodsRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenActivationMethodsResponse>
  <ActivationMethods>
     <ActivationMethod>
        <ActivationMethodType>EMA</ActivationMethodType>
        <ActivationMethodValue>AXXXXXXD@mc.com</ActivationMethodValue>
        <ActivationMethodId>123123122</ActivationMethodId>
        <ResendIndicator>FALSE</ResendIndicator>
     </ActivationMethod>
     <ActivationMethod>
        <ActivationMethodType>CLC</ActivationMethodType>
        <ActivationMethodValue>(555)123-4567</ActivationMethodValue>
        <ActivationMethodId>123123123</ActivationMethodId>
        <ResendIndicator>FALSE</ResendIndicator>
    </ActivationMethod>    
  </ActivationMethods>
</TokenActivationMethodsResponse>

```

### Código de ativação do token reenviar


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/resendactivationcode



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/resendactivationcode



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/resendactivationcode

p >

Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<UpdateTokenAssuranceRequest>
<TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
<CommentText>Comment</CommentText>
<AuditInfo>
   <UserId>A1435477</UserId>
   <UserName>John Smith</UserName>
   <Organization>Solid Bank Inc</Organization>
   <Phone>5555551234</Phone>
</AuditInfo>
</UpdateTokenAssuranceRequest>


```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<UpdateTokenAssuranceResponse>
   <Token> <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
      <CommentId>1234</CommentId>
   </Token>
</UpdateTokenAssuranceResponse>

```

### Pino móvel Reset token


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/resetmobilepin



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/resetmobilepin



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/resetmobilepin



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenResetMobilePinRequest>
      <AuditInfo>
         <Organization>Any Bank</Organization>
         <Phone>5555551234</Phone>
         <UserId>A1435477</UserId>
         <UserName>John Smith</UserName>
      </AuditInfo>
      <CommentText>Confirmed cardholder identity.</CommentText>
      <ReasonCode>N</ReasonCode>
      <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
   </TokenResetMobilePinRequest>

```


Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<TokenResetMobilePinResponse>
   <Token>
 <TokenUniqueReference>DAPLMC00000000088c58c3abf5fd4502a47b99f554966368</TokenUniqueReference>
      <CommentId>2356</CommentId>
   </Token>
</TokenResetMobilePinResponse>

```

### Atualizar token Assurance


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/token/updatetokenassurance



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/token/updatetokenassurance



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/token/updatetokenassurance



Solicitação:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<UpdateTokenAssuranceRequest>
<To
```
kenUniqueReference > DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c </TokenUniqueReference > < CommentText > comment </CommentText > < AuditInfo > < userid > A1435477 </userid > < username > John Smith </username > < Organization > sólido Bank Inc </Organization > < telefone > 5555551234 </Phone > </AuditInfo > </UpdateTokenAssuranceRequest >

Resposta:



MDES cs Update token resposta de garantia


- MDES cs Update token resposta de garantia



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<UpdateTokenAssuranceResponse>
   <Token> <TokenUniqueReference>DWSPMC00000000010906a349d9ca4eb1a4d53e3c90a11d9c</TokenUniqueReference>
      <CommentId>1234</CommentId>
   </Token>
</UpdateTokenAssuranceResponse>

```

### Status do sistema


**URL de produção**



> https://API.MasterCard.com/MDES/csapi/v2/SystemStatus



**URL MTF**



> https://API.MasterCard.com/MDES/csapi/MTF/v2/SystemStatus



**URL sandbox**



> https://sandbox.API.MasterCard.com/MDES/csapi/v2/SystemStatus



Resposta:



Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<SystemStatusResponse>
 <CommentText>System is fully operational.</CommentText>
 <LastStatusDateTime>2015-01-20T18:04:35-06:00</LastStatusDateTime>
</SystemStatusResponse>

```

## Erros

* * *


Esta seção descreve os erros que podem ser retornados da API de serviço ao cliente MDES.



Em geral, uma resposta http 400 é retornada quando um erro de validação do aplicativo ou erro de processamento ocorreu. HTTP 500 é retornado para uma falha de serviço interno.


- Para APIs de pesquisa e transações, quando nenhum resultado for encontrado, a resposta será um http 200 (sucesso), não um http 400 (erro).
- A resposta para a API de atualização de token do emissor ID de configuração do produto quando a ID é inválido, retornará http ' 400 ' com o erro ' INVALID\_FIELD\_VALUE ' em vez de http 200 com XML vazio (sem explicação).
- A partir de abril de 2016, para a API de comentários, quando nenhum resultado for encontrado, a resposta será um http 200 (sucesso), não um http 400 (erro).
- A partir de abril de 2016, a resposta para a API de atualização de token quando a nova conta Pan é inválido ou não no intervalo como a do Pan atual retornará http 400 com o erro ' INVALID\_FIELD\_VALUE ' em vez de http 200 com XML vazio (sem explicação).



Consulte a referência da API para um entendimento completo das regras de validação na solicitação.


#### Estrutura e descrições de elementos


Xml


- Xml



![](https://developer.mastercard.com/img/codebox/icon-codebox-download.svg)Download



![](https://developer.mastercard.com/img/codebox/icon-codebox-copy.svg)



Cópia



![](https://developer.mastercard.com/img/codebox/icon-codebox-fullscreen.svg)Tela cheia


```
<Errors>
   <Error>
      <Source>INPUT</Source>
      <ReasonCode>EMPTY_RESULT</ReasonCode>
      <ErrorCode></ErrorCode>
      <Description>Empty result for the given request.</Description>
      <Recoverable></Recoverable>
   </Error>
</Errors>

```


**Erros**Um elemento usado para encapsular uma coleção de erros que ocorreram durante uma única solicitação.



ErrorS **. Error** um elemento usado para encapsular os detalhes de uma única ocorrência de erro.





ErrorS **. Error. Source** **tipo**: String **Descrição**: identificador exclusivo que tenta definir o campo em error quando disponível. Se um campo específico não puder ser identificado, o "sistema" será devolvido.**exemplo**: ATMs. ATM. Location. Address. linha1





**Errors. Error. ReasonCode** **tipo**: String **Description**: indicador que identifica o motivo do erro.**exemplo**: EMPTY\_RESULT



**Errors. Error. ErrorCode** **tipo**: **Descrição**da cadeia de caracteres: apenas uso interno. Usado pela MasterCard para ajudar com resolução de problemas.**exemplo**: E0010007



**Errors. Error. Description** **tipo**: **Descrição**: uma descrição textual do erro apropriado para o registo e pode comunicar detalhes adicionais relacionados com o código de razão.**exemplo**: o campo data está ausente.



ErrorS **. Error. recuperá** vel **tipo**: **Descrição**: um indicador indicando se é razoável repetir uma solicitação com falha.**exemplo**: true


### Códigos de razão


| ReasonCode | Descrição | Tipo de erro | | --- | --- | --- || NOT\_SUPPORTED | Não há suporte para a API, ou uso específico da API.**Exemplo:**


- Token Activate não é possível e, portanto, não é suportado para tokens de CAF.
- Tipo de token do token solicitado para ativação é "CAF" e a solicitação é atualizar IssuerProductConfigurationId.



**API ' s afetados por este erro:**Token Activate, atualização de token, transações, métodos de ativação de token, código de ativação de token reenviar, pino móvel de redefinir token ou garantia de token de atualização



| 400 processamento | | EMPTY\_RESULT | A API não processou com êxito porque o parâmetro de entrada usado não pôde ser encontrado no sistema. Aplica-se a ' ação-like ' API solicitações, such as token suspender.**Exemplo:**


- O fornecido TokenUniqueReference não pôde ser encontrado quando um token suspender solicitação é feita.



**Nota:**Essa resposta de erro (http 400) não é usada para solicitações de API de ' pesquisa-LIKE ', incluindo pesquisa e transações. Nesses casos, a resposta será um http ' 200 ' (sucesso) com um corpo vazio.**API ' s afetados por este erro:**Token Activate, atualização de token, suspender token, cancelar a suspensão do token, excluir token, histórico de status do token, comentários de token, transações, métodos de ativação de token, código de ativação de token reenviar, PIN de redefinição de token, ou atualizar token de garantia



| 400 processamento | | INVALID\_TOKEN\_STATUS | Usado quando uma ação é solicitada que alteraria o status de token, mas essa solicitação é inválido dado o status de token atual.**Exemplos:**Quando o status do token está ativo ou suspenso, e uma solicitação de ativação é recebida.


- Quando o status do token é excluído e uma solicitação de suspensão é recebida.



**API ' s afetados por este erro:**Token ativar, suspender token ou cancelar a suspensão de token



| 400 processamento | | INVALID\_WORKFLOW | Usado quando uma ação é solicitada que não alteraria o status de token, mas essa solicitação é inválido dado o status de token atual.**Exemplos:**


- Quando o status do token está em andamento, e uma atualização ou redefinir solicitação de PIN móvel é recebida.
- Quando o status do token está ativo ou suspenso, e uma solicitação de métodos de ativação é recebida.
- Quando status do token é excluído e um métodos de ativação, atualizar ou redefinir solicitação de PIN móvel é recebida.



**API ' s afetados por este erro:**Código de ativação do token reenviar, PIN de reset de token Mobile, garantia de token de atualização ou métodos de ativação de token



| 400 processamento | | INVALID\_CONDITIONAL\_FIELD | Campo condicional inválido-vários campos condicionais presentes.**Exemplo:**


- Usado quando uma solicitação é feita que inclui tanto TokenUniqueReference e conta Pan quando apenas um desses deve ser fornecido.
- Mais de um desses parâmetros (TokenUniqueReference, Pan da conta, PaymentAppInstanceId, token, ID de comentário ou AlternateAccountId) são fornecidos para uma chamada para a API de pesquisa.
- Ocorre quando a API de atualização de token é chamada com combinações de campo condicional:
- 1. IssuerProductConfigurationId com qualquer NewAccountPan, AccountPanSeqNum ou ExpirationDate ou vice-versa.
- 1. TokenUniqueReference com CurrentAccountPan.

>

**API ' s afetados por este erro:**Token Activate, atualização de token ou pesquisa



| 400 validação | | INVALID\_FIELD\_FORMAT | Formato de campo inválido-usado quando caracteres inválidos são incluídos em um determinado campo, como caracteres alfabéticos quando o campo só pode conter caracteres numéricos.**Exemplo:**


- O Pan da conta não é numérico.
- ExpirationDate não corresponde ao formato MMYY válido.



**API ' s afetados por este erro:**Pesquisa, token Activate, atualização de token ou código de ativação de token reenviar



| 400 validação | | INVALID\_FIELD\_LENGTH | Comprimento de campo inválido-usado quando o número de caracteres fornecidos em um campo específico na solicitação é ou muito poucos ou muitos.**Exemplo:**


- Quando o comprimento do Pan da conta não estiver entre 9-19 dígitos em uma solicitação de pesquisa.



**API ' s afetados por este erro:**Token ativar, atualização de token, suspender token, cancelar a suspensão do token, excluir token, histórico de status do token, transações de comentários de token, métodos de ativação de token, código de ativação de token reenviar, pino móvel de redefinição de token, garantia de token de atualização ou pesquisa



| 400 validação | | INVALID\_FIELD\_VALUE | Valor de campo inválido-usado quando o valor fornecido em um campo específico na solicitação contém um valor inesperado ou sem suporte.**Exemplo:**


- Para um token suspender solicitação o dispositivo para o token é perdido ou roubado ou o token para o dispositivo foi envolvido em transação fraudulenta.



**API ' s afetados por este erro:**Token ativar, atualizar token, suspender token, anular a suspensão do token, excluir token, token reenviar código de ativação, ou token Reset Mobile PIN



| 400 validação | | INVALID\_REQUEST | Este foi um pedido inválido.**Exemplo:**


- Usado quando o token fornecido ou pan conta não pertence realmente ao solicitante.
- Sempre que o tipo de cliente não coincidir com o cliente solicitando o serviço.



**API ' s afetados por este erro:**Pesquisa, token Activate, atualização de token, token Suspend, anular suspensão de token, excluir token, histórico de status do token, comentários de token, transações, métodos de ativação de token, código de ativação de token reenviar, PIN de redefinição de token, ou atualizar token de garantia



| 400 validação | | MISSING\_CONDITIONAL\_FIELD | Campo condicional ausente-usado quando a solicitação está faltando um campo que era esperado dada uma escolha de campos para usar, determinado estado do sistema ou outras restrições do sistema.**Exemplo:**


- Quando uma solicitação de ativação de token contém uma ID de instância do aplicativo Pan ou de pagamento de conta, mas não ambas.
- Quando qualquer um dos parâmetros (TokenUniqueReference, Pan da conta, PaymentAppInstanceId, token, ID de comentário ou AlternateAccountId) não estão disponíveis para uma solicitação de pesquisa.



**API ' s afetados por este erro:**Token Activate, atualização de token ou pesquisa



| 400 validação | | MISSING\_REQUIRED\_FIELD | Campo obrigatório ausente-usado quando a solicitação está faltando um campo obrigatório.**Exemplo:**


- Quando a referência exclusiva do token está ausente de uma solicitação de suspensão de token.
- Faltando informações de auditoria inteira.
- UserId faltando em informações de auditoria.



**API ' s afetados por este erro:**Pesquisa, token Activate, atualização de token, token Suspend, anular suspensão de token, excluir token, histórico de status do token, comentários de token, transações, métodos de ativação de token, código de ativação de token reenviar, PIN de redefinição de token, ou atualizar token de garantia



| 400 validação | | INTERNAL\_SERVICE\_FAILURE | O sistema tinha uma exceção interna.**API ' s afetados por este erro:**Pesquisa, token Activate, atualização de token, token Suspend, anular suspensão de token, excluir token, histórico de status do token, comentários de token, transações, métodos de ativação de token, código de ativação de token reenviar, pino móvel de redefinição de token ou garantia de token de atualização | 500 processamento |


## Quais APIs podem ser usadas em cada status de token

* * *




| API |  Em andamento status |  Status ativo |  Estado suspenso | Suprimido | | Pesquisa | Sim | Sim | Sim | Sim | | Token suspender | No | Sim | Sim \* | No | | Não suspender token | No | No | Sim \* \* | No | | Excluir token | Sim | Sim | Sim | No | | Atualização de token (FPAN/configuração do produto) | No | Sim | Sim | No | | Token Reset Mobile PIN | No | Sim | Sim | No | | Comentários de token | Sim | Sim | Sim | Sim | | Histórico de status do token | Sim | Sim | Sim | Sim | |Transações | No | Sim | Sim | Sim | | Métodos de ativação de token | Sim \* \* \* | No | No | No | | Código de ativação do token reenviar | Sim \* \* \* | No | No | No | | Token ativar | Sim \* \* \* | No | No | No | | Garantia de atualização de token (nível de garantia de token) | No | Sim | Sim | No |





\* Capacidade de suspensão múltipla significa que é possível suspender um token já suspenso \* \* múltipla capacidade de suspensão significa que é possível suspender um token e ainda ser suspenso!As APIs relacionadas à ativação só são aplicáveis quando um token foi configurado, mas ainda não está ativado (caminho amarelo)


## Mensagens de rede e chamadas de API de pre-digitalização

* * *


Determinadas ações executadas por um representante de atendimento ao cliente usando o aplicativo de atendimento ao cliente podem resultar em uma mensagem de rede de pre-digitalização ou chamada de API que está sendo enviada para o emissor.A tabela a seguir fornece um resumo de alto nível das mensagens de rede de pre-digitalização ou chamadas de API que resultam de ações específicas de aplicativos de serviço ao cliente.



| API de atendimento ao cliente | Mensagem de rede | API de pré-digitalização | | Token ativar | Notificação de evento de token (TVN) | notifyServiceActivated | | Atualização de token | None | None | | Token suspender | Notificação de evento de token (TVN) | notifyTokenUpdated | | Não suspender token | Notificação de evento de token (TVN) | notifyTokenUpdated | | Excluir token | Notificação de evento de token (TVN) | notifyTokenUpdated | | Comentários de token | None | None | | Código de ativação do token reenviar | Notificação de código de ativação (ACN) | deliverActivationCode | | TokenResetMobilePIN | None | None |


## Apoio

* * *

### Faqs


Não há FAQs para esta API.
