**App:** Aplicativo para promover conexões sociais "Tinder" - Plano Gratuito

07 de junho de 2021

Autor: Gustavo Vieira

## 1. Introdução
**1.1 Objetivo:** O mundo atual carece de conexões humanas. Assim, o Tinder é um aplicativo mobile Android e iOS versão 1.0 com o propósito de promover apresentações entre duas pessoas que estejam em localizações próximas.

**1.2 Público alvo:** 
pessoas, maiores de 18 anos dispostas a fazer novas conexões sociais

**1.3 Escopo geral do aplicativo:** 
cada usuário terá um perfil pessoal, com informações pessoais, interesses, fotos e o local em que está. A partir da geolocalização, o aplicativo apresentará o perfil de outras pessoas disponíveis no range de localização setado pelo usuário, dentro da faixa etária delimitada e de acordo com a preferência sexual do usuário (masculino e feminino). Assim, o "usuário A" poderá analisar o perfil do "usuário B" e escolher se conectar ou não ("dar um like"). Caso o "usuário B" também tenha interesse de se conectar com o "usuário A", será promovida a conexão entre os usuários (match). Após a conexão, uma funcionalidade de bate-papo será disponibilizada para a interação entre eles. Esta é a versão gratuita do aplicativo. Há ainda a possibilidade de um "superlike"onde o "usuário B" recebe a informação de que o "usuário A" demonstrou o interesse na conexão. 

## 2.1 Perspectiva do produto: 
**2.2 Funções do produto:**
* signup;
* login;
* configuração: configuração de dados básicos de conta, com e-mail, senha, nome de usuário, idade, foto de perfil, localização, interesses;
* perfil: fotos adicionais, breve descrição, interesses, redes sociais; 
* chat: interação de texto, com possibilidade de mandar arquivos;
* lista de conexões feitas: tabela com as conexões feitas com sucesso por esse usuário;
* notificações de conexão, mensagem ao usar em segundo plano.

**2.3 Características do usuário:** 
usuários, maiores de 18 anos dispostos a fazer conexões pessoais. É esperada um maior engajamento maior do público solteiro, de faixa etária adulta e disposto a fazer novas conexões. 

**2.4 Ambiente operacional:**
mobile compatível com Android e iOS 

**2.5 Restrições do projeto e implementação:** 
* acesso GPS;
* funcionamento online; 
* assédio;
* medo do usuário disponibilizar suas informações.

**2.6 Suposições e dependências:**
serviço de geolocalização, acesso à redes sociais, falta de internet em regiões de interior

**2.7 Pendência:** 
há versão paga, com configurações diferentes da versão gratuita que não serão abordados neste docuemnto.
 
## 3. Requisitos de interface
**3.1 Interface do usuário (UI):**
a interface deve ser intuitiva, assegurar a motivação e o engajamento do usuário (aspecto de gamificação é desejável). Além disso, deve garantir a fidelidade de navegação, e prevenção de erros. 

**3.2 Interfaces de comunicação:** 
deve haver feedback das ações feitas pelo usuário, como negativo para não desejo de conexão, positivo para desejo de conexão, momento wow para alerta de conexão feita.
 
 
## 4.1 Funcionalidade escolhida para detalhar: 

**Funcionalidade de Conexão**

**Descrição:**
O objetivo desta funcionalidade é conectar os usuários. Será apresentado foto, nome, idade e opção de ver mais informações e fotos do usuário exibido (usuário B). O usuário A do aplicativo poderá avaliar e escolher se deseja se conectar. 

**Comandos básicos:** 

* Conectar com a pessoa exibida;
* Não conectar com a pessoa exibida;
* Avançar ou retroceder fotos do usuário exibido;
* Disponibilizar mais informações do perfil do usuário exibido;
* Fazer uma super conexão para dar preferência em se conectar com esta pessoa e ainda avisar a pessoa exibida do desejo que o "usuário A" tem em se conectar. 
 
4.1.2: Referência de interface: 
[Link](https://www.canva.com/design/DAEgqJMUHY0/pnxI9I-O45tZ0J6AqMe-iQ/view?utm_content=DAEgqJMUHY0&utm_campaign=designshare&utm_medium=link&utm_source=viewer)

## 5.1 Requisitos não funcionais: 

* ser possível usar o aplicativo em vertical;
* retornar com o resultado de operações em até 5 segundos;
* rodar na plataforma Android a partir da versão 8.0;
* rodar na plataforma iOS a partir da versão 11;
* funcionar somente com acesso à internet;
* utilizar a permissão de acesso à biblioteca do celular smartphone;
* deve ter interfaces simplificadas, sem poluição visual;
* as informações do sistema devem ser de fácil consulta e cadastro;
* desenvolvimento na linguagem Swift e Java.

5.2 Regras de negócios: 
* Conexão: usuários só terão a conexão caso os dois tenham interesse;
* Desfazer conexão: um usuário poderá desfazer conexão;
* Excluir conta: usuário poderá excluir sua conta;
* Chat: só é disponibilizado a função de chat com a conexão disponível;
* O número de likes por dia é limitado na versão gratuita;
* Só é disponível uma superconexão (superlike) por dia na versão gratuita;
* Há planos pagos, Tinder Plus e Gold com configurações diferentes que não serão abordados nesta documentação.


***



Dúvidas, críticas sugestões são bem vindas. Fiquem à vontade em me procurar! 