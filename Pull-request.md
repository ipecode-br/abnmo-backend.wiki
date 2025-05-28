- **Toda `Pull Request` deve ser direcionada à branch `dev`. Qualquer outra branch de destino será ignorada e a `PR` removida.**
- **Nome**: utilize o mesmo nome da branch criada para sua tarefa. Exemplo: `feature/create-login-page`.
- **Reviewers**: solicite a revisão do seu código pelo seu par, caso não tenha, solicite a revisão de Tech Leads.
- **Labels**: adicione `labels` conforme sua categoria. Exemplo: `feature`, `fix`, `documentation`.
- Deverá conter, em sua mensagem, informações sobre o contexto, o que foi realizado e uma descrição objetiva para auxiliar a compreensão e avaliação.

Ao criar uma `Pull Request`, o template abaixo será automaticamente aplicado. Preencha, adicione ou remova informações conforme necessário.

---

## Tipo

- [ ] Bug fix: correção de um problema
- [ ] New feature (ready): adição de nova funcionalidade pronta para publicação
- [ ] New feature (incomplete): adição de nova funcionalidade, porém incompleta
- [ ] Refactor: refatoração de código
- [ ] Chore: alteração de documentação, pacotes ou testes, sem afetar o usuário final
- [ ] Release: nova versão da aplicação - somente para produção
- [ ] Other: especifique caso nenhuma opção acima se adeque

## Descrição

Forneça detalhes sobre esta Pull Request aqui. A descrição deve conter o contexto geral da alteração, seu objetivo e o que foi feito. Escreva de forma simples e direta, facilitando a compreensão de quem irá ler e revisar.

## Screenshots / Imagens / Videos

Se houver, adicione imagens, vídeos ou outro conteúdo multimídia aqui.

## Tarefas ou Issue

Adicione o ID e link da tarefa no `Taiga` ou inclua a `issue` aberta no repositório a qual esta `PR` se relacione, se houver.
Exemplos:
- [#00 - Título da tarefa](link-da-tarefa)
- [id-da-issue](link-da-issue)

## Checklist

- [ ] Eu revisei meu código
- [ ] As alterações passam pelos testes e lint locais
- [ ] Eu comentei em partes de maior complexidade para melhorar a compreensão (se aplicável)
- [ ] Eu criei testes para minha correção ou funcionalidade (se aplicável):
  - [ ] Testes unitários
  - [ ] Testes de integração

## Instruções para teste

Insira instruções para testes aqui, se necessário.

## Dependências

Indique se possui alguma dependência, como incluir nova `env`, aprovação de outra PR, conclusão ou criação de `endpoint`, configuração do servidor, etc.

Exemplo:

- Necessário incluir a variável de ambiente: `NOME_DA_ENV=`
- PR Pendente: [pr-pendente](link-da-pr)
- Depende do `endpoint`: `https://api.com/exemplo`