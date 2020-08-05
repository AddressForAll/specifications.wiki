Draft em avaliação para [incluir como documento oficial](https://github.com/AddressForAll/specifications/tree/master/docs).

## A plataforma no Estatuto e no Regimento interno do Instituto

Conforme a [cláusula 6.2](http://addressforall.org/_private/A4A-Estatuto2020-04-03.htm#term-PlataformaProjetos) do Estatuto do Instituto:

> Projetos técnicos, com maior abertura para a colaboração da comunidade, serão organizados e mantidos na internet através da Plataforma de Projetos.
> * A cada projeto serão destacados  um ou mais membros efetivos, que assumirão a gestão do projeto na Plataforma de Projetos.

Além disso, na cláusula 8.1.4 é determinado que à Dir. Executiva cabe administrar o Instituto e:

> Apoiar os gestores de projetos da Plataforma de Projetos, e zelar pelo bom uso dos recursos repassados aos mesmos, intervindo quando necessário.

O Regimento Interno ainda não existe, de modo que o presente documento servirá também de subsídio para a construção do Regimento. 

## Recursos e gestão da Plataforma

O organograma do Instituto, ilustrado abaixo, prevê o uso de recursos humanos para
* [Suporte técnico](https://github.com/AddressForAll/suporte): atendimentos e serviços de apoio técnico ao uso da infraestrutura do Instituto e seus projets.
* Preparo de dados: ver [workflow na Spec02](https://github.com/AddressForAll/specifications/blob/master/docs/spec02-workflow.md#spec021---workflow-geral)
* Desenvolvimento de software: além de desenvolver podem apoiar a revisão de processos (Spec02) para sua posterior   automação. 
 
![](https://github.com/AddressForAll/specifications/raw/master/docs/assets-spec02/image3.png)

Os recursos humanos são utilizados,  em boa parte, para manter o site e as ferramentas gerais de gestão dos associados e gestão e manutenção dos projetos, incluindo a a infraestrutura da própria Plataforma de Projetos. Conforme o Instituto amadurece e deixa de demandar o aperfeiçoamento de suas ferramentas, os recursos humanos podem também ser utilizados para ao desenvolvimento de novos projetos, ou seja, podem ser aplicados nos projetos que se encontram "plugados" na Plataforma.

## Ciclo de maturidade dos projetos

Alguns projetos, tais como o Projeto AddressForAll, podem ser mantidos indefinidamente no Instituto. Os demais são apoiados para que um dia sigam sozinhos, de forma sustentável, sem dependência técnica ou jurídica do Instituto:

1. **Idealização e planejamento**: ideias são constantemente debatidas, e podem em algum momento ser melhor estruturadas e formalizadas. Um requisito mínimo para esta etapa seria a documentação da ideia na forma de [*white paper*](https://en.wikipedia.org/wiki/White_paper) e um cronograma de longo prazo. Sob curadoria do Conselho Consultivo ou Conselho Fiscal, essa documentação formal pode ser registrada de forma análoga às [Specs](https://github.com/AddressForAll/specifications).

2. **Incubação**: o processo de [incubação de projetos](https://en.wikipedia.org/wiki/Business_incubator) começa pela sua aprovação na Diretoria Executiva ou Assembleia Geral. O instituto fornece apenas infraestrutura, reutilizada da sua própria ou demais projetos. Investimentos específicos, em recursos humanos e financeiros, devem ser conseguidos já pelo projeto e com previsão de prestação de contas, plano de metas, etc.

3. **Sustentabilidade**: o projeto demonstra capacidade de autonomia, captação  de recursos, estabilidade de software e de gestão dos recursos, etc.

4. **Incorporação**: o projeto adquire personalidade jurídica própria, em geral na forma de [Condomínio Voluntário](https://wiki.openstreetmap.org/wiki/Brazil/Entidade/Condom%C3%ADnio_Volunt%C3%A1rio_no_C%C3%B3digo_Civil), mas sendo permitidos também Fundação, Associação, Cooperativa ou Sociedade Anônima. Neste processo há também o comprometimento de membros do projeto e/ou membros externos convidados, a doarem patrimônios tais como nomes de domínio, ou suprimentos tais como horas de processamento (_hosting_), etc.

5. **Vida independente**: mesmo tendo o Instituto como co-proprietário, o antigo projeto se tornou uma entidade independente, não existem mais vínculos ou compromissos entre o Instituto e a nova entidade, exceto por eventuais compromissos definidos em contrato entre as partes.

Muitos projetos "morrem" ou simplesmente não tinham em seu planejamento uma vida duradoura. Em meio a adversidades ou falhas de planejamento os projetos podem eventualmente ser *congelados*. Dos poucos que sobrevivem, a meta sempre é o ciclo de vida completo.

## Projetos vigentes

Em junho de 2020 o Instituto AddressForAll apresentava os seguintes projetos em sua Plataforma de Projetos:

* **Projeto AddressForAll**: ativo. Principal projeto da Plataforma. Sub-projetos técnicos: 
  - [AddressForAll](https://github.com/AddressForAll/AddressForAll): repositório de referência, apenas para postar *issues* gerais.
  - [WS](https://github.com/AddressForAll/WS):  *Core infrastructure for AdressForAll Web Services*
  - [sql-term](https://gitlab.com/addressforall/sql-term)
  - [mini-world](https://github.com/AddressForAll/mini-world)
  - [pgrest-lake](https://gitlab.com/addressforall/pgrest-lake)

* **Projeto "SEM NOME"** para a [preservação digital](https://en.wikipedia.org/wiki/Digital_preservation) da [IDE](https://en.wikipedia.org/wiki/Spatial_data_infrastructure) dos municípios do Brasil: ativo. O Projeto AddressForAll e o OpenStreetMap (entidade externa) são seus principais usuários e apoiadores.

   - [digital-preservartion-BR](https://github.com/AddressForAll/digital-preservartion-BR) (congelado e aguardando definição Amazon ou Alibaba)

* **Projeto OSM Codes**: congelado.

Além dos projetos *latu senso* foram incorporados à Plataforma, para fins de gestão e alocação de recursos, elementos da infraestrutura do Instituto:

* [site](https://github.com/AddressForAll/site): portal contendo site institucional, site da Plataforma e APIs.
* [Suporte](https://github.com/AddressForAll/suporte)
* [Specifications](https://github.com/AddressForAll/specifications)
* [Hidden-docs](https://gitlab.com/addressforall/hidden-docs): complemento "secreto" do specifications.  

------

## TUTORIAIS DA PLATAFORMA

Cada projeto da Plataforma, acima listado, pode ter um ou mais repositórios git vinculados, de modo que o melhor local para as *issues* é nos respectivos repositórios. Para o caso de não haver ainda git ou simplesmente não fazer sentido o uso de um git para uma *issue* de tarefa geral do instituto, pode-se postar a *issue* [em meio às *issues do git AddressForAll*](https://github.com/AddressForAll/AddressForAll/issues) (no futuro isso será revisto).

Quanto ao **Kanban de tarefas** gerenciadas pela Diretoria Executiva do Instituto, está centralizado na interface *"Github projects"* da raíz dos repositórios git da AddressForAll no Github, [orgs/AddressForAll/projects](https://github.com/orgs/AddressForAll/projects).  

### Como usar as issues e o kanban de alocação de tarefas

<img src="https://guides.github.com/features/issues/listing-screen.png" width="380" />
 
Desde o sistema de [tickets do suporte](https://github.com/AddressForAll/suporte/blob/master/docs/tickets.md#gest%C3%A3o-dos-tickets) até a formalização de tarefas das diversas equipes técnicas, tudo no Instituto AddressForAll, em 2020, está sendo feito a partir da [interface de *issues* do Github](https://docs.github.com/en/github/managing-your-work-on-github/managing-your-work-with-issues). Cada projeto tem a sua, e  [aqui temos as issues gerais](https://github.com/AddressForAll/AddressForAll/issues) (ex. [Ouvidoria](https://github.com/AddressForAll/AddressForAll/issues/1)). Para listar todos os projetos navegue por [`git.AddressForAll.org`](http://git.AddressForAll.org).

Para poder postar a sua issy é preciso ter [se cadastrar no Github](https://github.com/join), e **estar logado**. Para simplesmente **ler** as *issues*, é como uma página Web qualquer. Recomenda-se usar a [interface de busca por palavras-chave](https://docs.github.com/en/github/managing-your-work-on-github/using-search-to-filter-issues-and-pull-requests) quando houverem muitas ou estiver procurando por algo muito específico. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/Kanban_board_example.jpg/270px-Kanban_board_example.jpg)

O [Kanban eletrônico](https://en.wikipedia.org/wiki/Kanban_(development)) é como um quadro para anúncio do status das tarefas. No momento estamos usando o kanban que melhor se integra à gestão de *issues* que é o "project" do Github.

### Repositórios de issues ativas
* [Suporte](https://github.com/AddressForAll/suporte/issues): equipe de suporte técnico, diversas frentes.

* [_Specifications_](https://github.com/AddressForAll/WS/specifications): normas técnicas e especificações formais, tendo o Instituto ou seus projetos como autoridade emitente do documento.

* [WS](https://github.com/AddressForAll/WS/issues): *Web Server*, software embarcado no nosso servidor.

* [Digital Preservartion Brasil](https://github.com/AddressForAll/digital-preservartion-BR/issues): preservação digital de longa duração (perspectiva de décadas)... É mais do que um simples "backup dos mapas".

### Inglês ou português?
Boa pergunta, ainda estamos pensando nisso... Por hora é mais simples e barato em português, mas alguns docs e issues já nascem em inglês para não dar trabalho depois.

### Outros tutoriais indicados

* https://github.com/features/project-management/

     -  https://docs.github.com/en/github/managing-your-work-on-github/creating-a-project-board#creating-an-organization-wide-project-board
     
* https://docs.github.com/en/github/managing-your-work-on-github/about-project-boards

* ...

