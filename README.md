# ADO 3 — A stack completa no ar

Aluno: Jadi Borges  
Disciplina: Aplicações Web em Camadas  

---

## 1. Diagrama da stack em produção

### Diagrama
<img width="943" height="367" alt="image" src="https://github.com/user-attachments/assets/db21746b-63b3-474b-8268-eb1aaf220953" />


No meu projeto, a arquitetura em produção é composta por três camadas principais: front-end, back-end e banco de dados.

O front-end é a interface visual utilizada pelo usuário para interagir com o sistema da pizzaria, como visualizar produtos e realizar pedidos. Essa camada envia requisições HTTP para a API utilizando JSON como formato de comunicação, pois ele é leve, simples e amplamente utilizado em aplicações web.

A API, desenvolvida em Node.js com Express, é responsável por receber essas requisições, validar os dados, aplicar as regras de negócio e se comunicar com o banco de dados.

O banco de dados MySQL armazena todas as informações persistentes da aplicação, como usuários, produtos e pedidos. Quando a API precisa consultar ou salvar informações, ela faz queries no banco e recebe os dados de volta.

O GitHub entra nessa arquitetura como centralizador do código. Tanto a hospedagem da API quanto a do front-end ficam conectadas ao repositório. Sempre que um novo código é enviado com git push, a plataforma detecta as alterações e inicia um novo deploy automaticamente.

---

## 2. Front-end consumindo a API em produção

Para o front-end, utilizei Angular. Essa camada é responsável por renderizar a interface e consumir a API em produção.

Ao invés de utilizar localhost, configurei a aplicação para consumir a URL pública da API hospedada no Railway.

URL da API em produção:

https://projeto-pizzaria-production.up.railway.app

Exemplo de endpoint consumido pelo front-end:

GET /produtos

### Print do front-end consumindo a API
<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/fcd6a3f1-5419-410b-bc5d-2fc64869ac7b" />
<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/cc80895e-0234-4d7d-93a5-bccc03e15e94" />



### Print do Network no DevTools
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/fbcd112c-2193-4c56-90a3-0b03fac062df" />


No DevTools do navegador é possível observar a requisição sendo enviada para a API e a resposta retornando corretamente em formato JSON.

---

## 3. Como o GitHub conecta tudo

Separar front-end e back-end em repositórios diferentes faz sentido porque cada camada possui responsabilidades diferentes.

O front-end lida com interface, componentes visuais e experiência do usuário.

Já o back-end lida com regras de negócio, autenticação, segurança e acesso ao banco de dados.

Manter tudo separado facilita organização, manutenção e deploy.

As plataformas de hospedagem ficam conectadas ao GitHub e monitoram a branch principal do projeto.

Quando eu executo um git push, o GitHub recebe as alterações e automaticamente notifica a plataforma de hospedagem.

No Railway, observei que o processo funciona em etapas:

1. Detecta novo commit  
2. Faz build da aplicação  
3. Instala dependências  
4. Inicia o servidor  
5. Disponibiliza a nova versão em produção  

Isso permite atualizar a aplicação sem precisar subir manualmente arquivo por arquivo.

---

## 4. O que é CI/CD e por que existe

CI significa Continuous Integration (Integração Contínua).

Na prática, é o processo de integrar constantemente alterações de código feitas por diferentes desenvolvedores em um repositório compartilhado.

Isso ajuda a detectar erros cedo, antes que eles virem problemas maiores.

Em equipes, CI evita conflitos entre códigos que funcionam isoladamente, mas quebram quando unidos.

CD pode significar Continuous Delivery ou Continuous Deployment.

Continuous Delivery significa que a aplicação está sempre pronta para ser publicada, mas ainda existe uma aprovação manual antes do deploy.

Continuous Deployment vai além: toda alteração aprovada é publicada automaticamente em produção.

Nas ADOs, eu fiz manualmente várias tarefas:

- subir banco de dados  
- configurar variáveis de ambiente  
- subir API  
- conectar front-end com back-end  

Em uma pipeline real de CI/CD, tudo isso poderia ser automatizado.

Por exemplo, em uma equipe com 5 desenvolvedores trabalhando na mesma API, sem CI/CD um desenvolvedor poderia alterar uma rota enquanto outro muda o formato da resposta JSON.

Se essas mudanças fossem para produção sem testes automáticos, o front-end poderia parar de funcionar imediatamente.

Com CI/CD, testes e validações rodariam automaticamente antes do deploy, reduzindo muito esse risco.

---

## Evidências do projeto

### Print do terminal com a API local rodando
<img width="1918" height="1078" alt="Captura de tela 2026-06-12 120348" src="https://github.com/user-attachments/assets/6f154685-1488-49a4-9a1a-cfa8b2ae30e3" />


### Print do repositório conectado no Railway
<img width="1086" height="490" alt="image" src="https://github.com/user-attachments/assets/50eed38c-c7c7-43bc-9b40-aa10a3fc8c8e" />


### Print das variáveis de ambiente no Railway
<img width="1918" height="1078" alt="Captura de tela 2026-06-12 114317" src="https://github.com/user-attachments/assets/62629eaa-7071-4567-a272-c8e558af8eda" />


### Print do deploy concluído
<img width="1917" height="852" alt="image" src="https://github.com/user-attachments/assets/4e1c4c17-0ad2-42c5-87b7-150134b572e2" />


### Print da rota principal funcionando
<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/49d5ebf2-9e8f-45b8-9a92-bc75d02e08b6" />


### Print da rota /produtos funcionando
<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/0ab07d58-91b6-4774-8b42-759531448203" />
