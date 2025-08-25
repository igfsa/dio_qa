# O Dia a Dia de um QA: A Prática de Testes Manuais Funcionais

Repositório para desafio de módulo de QA da DIO.

O repositório possui este arquivo README.md, que contém todos os processos solicitados, conforme abaixo. Também possui PDF's do conteúdo, conforme solicitado.

* A documentação sugerida no desafio de projeto será entregue a partir de um repositório pessoal de cada aluno no Github.
* A seguinte documentação deverá ser anexada em PDF:
  * Um plano de fluxo de trabalho de desenvolvido e do ciclo de vida do bug conforme explicado
  * Um documento contendo no mínimo 2 User Stories pensadas e criadas por você em formato PDF.
  * Documentos de teste gerados no seu processo de estudo:
    * Mind-map de pelo menos 1 User Story
    * 2 casos de teste utilizando técnica step-by-step (no mínimo) com a configuração que preferir
    * 2 casos de teste utilizando BDD (no mínimo)

---

## Planejamento do fluxo de trabalho ##

Considerando a criação de um projeto de desenvolvimento, idealiza-se criar o fluxo de trabalho inicialmente priorizando bugs e novas funções/melhorias. 

### Bug ###

No processo de um bug, inicialmente é feita a validação do erro. Se não for um erro, a tarefa é fechada. Caso se confirme, é enviado para a equipe de desenvolvimento. Após atuação, a correção é avaliada. Se possuir problemas, volta para a equipe de desenvolvimento e se estiver ok, é enviada para deploy. 

![bug](media/bug.png )

### Melhoria ###

O fluxo de melhoria inicia com a avaliação de requisitos. Posteriormente é enviado para desenvolvimento. Foi considerada a abordagem code first, então após a equipe de desenvolvimento, a equipe de dados deve atuar. O passo seguinte é a validação da melhoria, em caso de falha, o processo volta para a equipe de desenvolvimento e em caso de sucesso, é enviado para deploy.

![melhoria](media/melhoria.png )

## Histórias do usuário ##

As histórias do usuário foram criadas considerando a página de login do projeto de demonstração [saucedemo](https://www.saucedemo.com/).

![sauce](media/sauce.png )

### Como usuário, desejo que eu possua um fácil acesso a alguma ferramenta de suporte na plataforma. ###

1. **Valor:** O Suporte é uma ferramenta crucial na implementação de sistemas. É um meio de melhorar o relacionamento com o cliente e auxiliar na identificação de erros em produção. Essa funcionalidade deve permitir que o cliente entre em contato com uma equipe para auxílio. Avaliar ferramentas externas disponíveis (Jira, Zendesk, TOPdesk, Zoho)
2. **Narrativa do usuário:** 
    * **Como:** Cliente
    * **Eu quero:** Acesso a alguma forma de suporte
    * **Para:** Ter respostas para possíveis dúvidas e ajuda ou solução para possíveis erros e problemas. 
3. **Requisitos:** 
* Atores: Cliente
* Interfaces: Avaliar possibilidades de acordo com a plataforma externa a ser utilizada.
* Dados:
  * Avaliação de plataforma externa.
  * Avaliação de integração com o sistema próprio. 
  * Criação das telas e links de acordo com a ferramenta externa. 
* Plataformas/Ambientes: 
  * Web/Web Mobile
  * Devem ser configurados os ambientes externos de produção e teste. 
  * Devem ser configurados os ambientes e integrações internos para produção e teste. 
* Critérios de acesso: 
  * Ideal a criação de um ponto de acesso universal para o sistema.

OU

1. Cenário: Cliente não tem cadastro na plataforma
   * Dado que o cliente esteja na tela de login 
   * E não esteja cadastrado no sistema
   * Quando clicar em Suporte
   * Então será redirecionado para página da ferramenta de suporte
  
2. Cenário: Cliente tem cadastro na plataforma
   * Dado que o cliente esteja cadastrado no sistema 
   * E esteja logado na plataforma
   * Quando clicar em Suporte
   * Então será redirecionado com autenticação para página da ferramenta de suporte 
  
### Como usuário, desejo acesso a ferramenta de trocar senha/esqueci minha senha na tela de login ###

1. **Valor:** Ferramentas de recuperação de acesso evitam que o usuário perca seus dados e informações na plataforma. É importante que validações de segurança adicional sejam implementadas visando a proteção dos dados e usuários. 
2. **Narrativa do usuário:** 
    * **Como:** Cliente
    * **Eu quero:** Funcionalidade de troca de senha
    * **Para:** Ter uma forma de recuperar acesso ou evitar problemas de segurança.
3. **Requisitos:** 
* Atores: Cliente
* Interfaces: 
    * ![sauce_rodape](media/sauce_rodape.png )
    * ![sauce_senha](media/sauce_senha.png )
* Dados:
  * Criação das telas. 
  * Implementação de API para verificar email e enviar confirmação. 
  * Avaliação de segurança do processo.
* Plataformas/Ambientes: 
  * Web/Web Mobile
  * Devem ser configurados os ambientes e integrações para desenvolvimento produção e testes. 
* Critérios de acesso: 
  * Ideal a criação de um ponto de acesso universal para o sistema.

Ou

1. Cenário: Cliente com cadastro deseja trocar senha
   * Dado que o cliente esteja na tela de login 
   * E entre na página de Trocar Senha
   * Quando inserir os dados
   * Então será enviado um email de confirmação
  
2. Cenário: Cliente sem cadastro ou com dados inseridos errados deseja trocar senha
   * Dado que o cliente esteja na tela de login 
   * E entre na página de Trocar Senha
   * Quando inserir os dados
   * Mas os dados estejam incorretos
   * Então não será enviado um email de confirmação
   * E uma mensagem de erro será enviada

## Casos de teste ##

Foram criados casos de testes para as duas histórias do usuário. 

&xrArr; A história do usuário para a ferramenta de suporte teve seus casos de testes criados utilizando a técnica step-by-step. Os cenários utilizados consideraram um usuário com acesso e um usuário sem acesso. 

* Cliente com cadastro 
![teste_suporte_user](media/teste_suporte_user.png)

* Cliente sem cadastro 
![teste_suporte_nouser](media/teste_suporte_nouser.png)

&xrArr; A história do usuário para a ferramenta de troca/redefinição de senha teve seus casos de testes criados utilizando BDD. Os cenários utilizados consideraram um usuário com dados de acesso válidos e um usuário com dados inválidos/incorretos. 

* Cliente inseriu dados válidos 
![teste_senha_ok](media/teste_senha_ok.png)

* Cliente inseriu dados inválidos 
![teste_senha_nok](media/teste_senha_nok.png)

## Mind Map ##

Foi criado um mapa mental para o projeto de suporte, identificando algumas necessidades e pontos do projeto. 

![mindmap_suporte](media/mindmap_suporte.png)
