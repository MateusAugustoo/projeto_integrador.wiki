# 1.Introdução
## 1.1 Finalidade
Este documento descreve a arquitetura de alto nível do software de venda de dispositivos eletrônicos usados, detalhando seus componentes principais e como eles se relacionam para atender aos objetivos definidos no Documento de Visão.
## 1.2 Escopo
O escopo deste documento inclui a descrição da arquitetura de alto nível do sistema, destacando os principais componentes, interfaces e relacionamentos necessários para a implementação bem-sucedida do software.

# 2.Visão de Casos De Uso
## 2.1 Atores dos Casos de Uso
| Ator | Descrição |
| --- | --- |
| Usuários | Os compradores e vendedores de dispositivos eletrônicos usados que utilizam a plataforma. |
| Equipe de Desenvolvimento | A equipe responsável pelo desenvolvimento, manutenção e aprimoramento do software. |
## 2.2 Descrição de Caso de Uso
| Caso de Uso | Descrição |
| --- | --- |
| Cadastro de Usuário | Permite que novos usuários se cadastrem na plataforma fornecendo informações como nome, email e senha. |
|                     | Usuário deve fornecer uma senha de no mínimo 6 caracteres, junto á um email valido |
|                     | caso esse email ou a senha não esteja com forme descrita ira informa ao usuario que esta incorreta as informações |
| Cadastro de Produtos | Permite que os usuários listem dispositivos eletrônicos para venda, incluindo detalhes como marca, modelo, condição e preço. |
| Navegação Drawer | Oferece aos usuários um menu lateral para navegar facilmente entre diferentes seções do software. |
| Rastreamento de Compras | Permite aos usuários acompanhar o status de suas compras, desde a confirmação do pedido até a entrega. |
| Anúncios | Permite aos usuários criar anúncios para vender seus produtos e também explorar e comprar produtos listados por outros usuários. |
| Avaliação de Anúncios | Após uma transação, os usuários podem avaliar anúncios com base em sua experiência, contribuindo para a qualidade dos anúncios na plataforma.|
| Favoritos | Os usuários podem adicionar produtos aos seus favoritos para acesso fácil no futuro e também têm a opção de remover produtos da lista de favoritos. |
| Filtro de Produtos | Oferece aos usuários a capacidade de aplicar filtros para buscar produtos com base em critérios específicos, como marca, preço, condição, etc. |
| Integração com Redes Sociais | Permite aos usuários realizar ações relacionadas às redes sociais, como compartilhar anúncios ou fazer login usando suas contas de redes sociais. |

# 3. Visão Logica
## 3.1 Classe
![DiagramaDeClass](https://github-production-user-asset-6210df.s3.amazonaws.com/110947775/271796610-f41fbc78-72a9-4372-bb5a-fff020571afb.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231129%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231129T171609Z&X-Amz-Expires=300&X-Amz-Signature=22323d70fd45ee57e95fbc152f251a72e4cd233ff41c5d601af1392360065971&X-Amz-SignedHeaders=host&actor_id=121727611&key_id=0&repo_id=697524325)
