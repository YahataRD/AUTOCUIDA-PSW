# AV2 de PSW — AutoCUIDA

Repositório: `YahataRD/AUTOCUIDA-PSW`, branch `main`, commit `b72814a0`.

A nota do produto é a do grupo. Quem não tem commit em código da aplicação de 07/10 até 08/12 às 18:30 recebe 60% dessa nota.

| Aluno | Nota |
| --- | ---: |
| Gabriel Felipe Martins da Silva | 92 |
| Rafael Duarte Yahata | 92 |
| Rafael Voigt Villas Boas | 92 |

## Nota do produto: 92/100

| Bloco | Pontos | Máximo |
| --- | ---: | ---: |
| API e persistência | 25 | 25 |
| Validação | 15 | 15 |
| JWT | 22 | 30 |
| Acesso ao dado | 30 | 30 |

## Pontos e arquivos

| Item | Arquivo | O que foi visto | Pontos |
| --- | --- | --- | ---: |
| Express com as rotas do app | `backend/src/app.js`, `modules/` | Veículos, itens de manutenção, serviços, cadastro e login | 8/8 |
| Dado sobrevive ao reinício | `backend/src/database.js` | MongoDB com Mongoose. `mongodb-memory-server` é usado só nos testes | 12/12 |
| Front chama a API | `frontend/src/data/vehicleApi.js` | No modo `backend` | 5/5 |
| Zod no front | `frontend/src/pages/`, `components/` | Todos os formulários | 5/5 |
| Zod no back | `backend/src/modules/*/schemas.js` | Mesmas regras do front | 7/7 |
| Erro na resposta | `middleware/errors.js` | 400 com mensagem por campo | 3/3 |
| Login e registro | `modules/auth/auth.routes.js`, `pages/AuthPage.jsx` | Tela e rota | 8/8 |
| Senha com hash | `auth.service.js` | bcrypt | 6/6 |
| Token, reenvio e sair | `AuthenticatedApp.jsx`, `middleware/authenticate.js` | Passport JWT; token em memória; sair descarta | 8/8 |
| Renovação | — | Não há. O token dura 2 h e depois exige novo login | 0/8 |
| Dono vem do token, lista filtrada | `modules/vehicles/repository.js` | Todas as consultas filtram pelo dono | 10/10 |
| Sem token, 401 | `middleware/authenticate.js` | Conferido | 5/5 |
| Recurso alheio | `modules/vehicles/service.js`, `maintenance/service.js` | 403 ou 404 | 10/10 |
| Perfil a mais | — | Perfil único; os 5 pontos entram na conferência do dono | 5/5 |

## O que foi executado

MongoDB 8 em Docker, API e Vite em Node 20 (o projeto declara Node 22.12; a API foi iniciada com `node --env-file=.env`), front com `VITE_DATA_MODE=backend`. Não há migrações; os índices são criados na subida. Dois usuários pela API e um terceiro pela tela.

| Execução | Resultado |
| --- | --- |
| Registro; e-mail repetido; dados inválidos | 201; 409; 400 com campos |
| Login; senha errada | 200, token de 7200 s; 401 |
| Hash no banco | `$2b$12$` |
| Rotas de renovação | 404 |
| Reinício da API e do banco | veículo, item e serviço continuam |
| `ownerId` forjado no corpo | 400, campo não permitido |
| B no veículo de A: ler, editar, odômetro, inativar | 403 |
| B nos itens e serviços de A: ler, editar, apagar, criar no veículo de A | 404 |
| Listas de B | vazias |
| Sem token; token adulterado | 401 |
| Pela tela: criar conta, entrar, cadastrar veículo, item e serviço | funcionou |
| Duplo clique (80 ms) em veículo, item e serviço | um registro de cada |
| Sair | volta à tela de entrada |

## Observações

- `npm start` sobe o json-server; a API Express com login é usada com `VITE_DATA_MODE=backend`, como o README explica. A correção usou esse modo.
- Recarregar a página exige novo login.
- A placa é única no sistema inteiro: um usuário não cadastra placa já usada por outro.
