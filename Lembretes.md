
## Subdomínios, portais e endpoints

Domínio puro (`AddressForAll.org`) e subdomínio `www.AddressForAll.org`: com HTTP ou HTTPS navegam no portal `AddressForAll.org`. Paths:

* _Path_ do país, por exemplo `AddressForAll.org/br` e seus sub-paths. <br/>Navegam para a apesentação dos dados do país (bem como apresentação e documentação dos seus _webservices_).

Subdomínio `git.AddressForAll.org`:

* Raiz redireciona para https://github.com/AddressForAll ou página explicando o projeto e seu lado *git*.
* Demais paths: HTTP ou HTTPS de `git.AddressForAll.org/{path}` redirecionam para `https://github.com/AddressForAll/{path}`

Subdomínio `docs.AddressForAll.org`: Portal da documentação técnica. Paths controlados:

* Raiz: hub para toda a documentação oficial do AddressForAll-Brasil ... Importante já ir separando e lembrando que é por país.
* `docs.addressforall.org/osms`. Já está sendo simulado em http://addressforall.org/osms/ . <br/>Nota. Reparar que o Projeto OSM-Stable (OSMS) está hospedado mas não é um projeto nosso. A página precisa ser diferenciada, com logo do OSM-BR.

Subdomínio `api.AddressForAll.org`: Endpoints para todas as APIs previstas. Vale a mesma separação de path baseado em `{pais}/{estado}/{cidade}` quando a API precisar filtrar jurisdições.


