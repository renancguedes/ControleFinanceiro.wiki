# Arquitetura do Projeto

O projeto segue o modelo de arquitetura em camadas, com separação clara entre responsabilidades:

## Camadas:
- **Domain**: Contém as entidades e interfaces.
- **Application**: Contém os casos de uso (serviços) e regras de negócio.
- **Infra**: Responsável por conectar a aplicação ao mundo externo (Bancos de Dados, API's, serviços externos...).
- **Web**: Apresentação e interação com o usuário (Controllers, Views, ViewModels).