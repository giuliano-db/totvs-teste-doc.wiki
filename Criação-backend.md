## Backend


1) Backend
- Criação do projeto através do site do _springBoot_
- Definição da arquitetura padrão _springboot_ contendo as camadas de _resouces_, _service_ e _repository_.
- Criação dos endpoints dos serviços REST respeitando os princípios de uma _api_ REST.
- Criação de uma base de dados em memória
- Foram criadas as duas entidades (Pessoa e Telefone) para atender os requisitos do sistema.
- As configurações usadas no _springboot_ foram para aceitar as restrições de _CORS_ e a configuração do _SWAGGER_, para chamadas a API.
- Foi criada algumas _exceptions_ para gerenciar alguns comportamentos de validações
- Foi criado um _BeanValidation_ para atender a necessidade de validar se um campo possuí caracteres únicos.
- Criada uma camada de _DTO_ para disponibilizar as entidades via _REST_.
- Criação de testes unitários utilizando _junit_.