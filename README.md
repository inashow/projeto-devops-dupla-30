# Projeto DevOps: dupla-30

Site: https://inashow.github.io/projeto-devops-dupla-30/  
Status: https://inashow.github.io/projeto-devops-dupla-30/status.html  
Imagem: `ghcr.io/inashow/projeto-devops-dupla-30`

## O fluxo completo

1. Enviamos o código com `git push`; o CI executa os quatro testes e constrói a imagem de validação.
2. Na branch main, o fluxo de Pages testa o código, gera o status e publica o site se os testes passarem.
3. Criamos e enviamos uma tag, como `git tag v3` e `git push origin v3`, para disparar a publicação da imagem.
4. O fluxo testa, constrói com `--build-arg APP_VERSION` e envia a imagem versionada ao ghcr.io.
5. No Codespace, usamos `docker pull` e `docker run -p 5030:5030`, e conferimos a API com `curl`.

## Linha do tempo

- **v1 — ef3f8c2:** API com a identificação da dupla e `APP_VERSION=v1`, publicada por tag. `/saude` respondeu com `{"status":"ok","versao":"v1"}`.
- **v2 — 8e01205:** Luan alterou a porta de execução para 5031. Os testes e a publicação passaram, mas o mapeamento 5030:5030 não alcançou a API.
- **v3 — 22c99c3:** Arthur usou `git revert --no-edit 8e01205`, restaurando a porta 5030 sem apagar o histórico, e publicou a tag v3. Ambos validaram `/saude` com versão v3 e os quatro testes no contêiner.

## O que os testes não pegaram

Os testes usam o cliente de teste do Flask, que chama as rotas sem abrir uma porta de rede. Eles verificaram as respostas, mas não a combinação da porta de execução com o mapeamento do Docker. Os logs da v2 mostraram 5031 e o curl para localhost:5030 falhou. Acrescentaríamos, antes do push da imagem ao registro, um teste que inicia a imagem com 5030:5030, aguarda a inicialização e exige HTTP 200 e a versão esperada em /saude, com limite de espera e exibição dos logs em caso de falha.

## Rollbacks

Primeiro voltaríamos operacionalmente para a imagem v1 para recuperar o serviço. Depois corrigiríamos a origem com git revert, testes e uma nova imagem v3. A troca do contêiner não corrige o código no repositório.

Tempos observados de recuperação: Arthur **0,747 s** e Luan **0,786 s**. Foram medições automatizadas do início dos comandos de substituição até o primeiro curl válido da v1; não incluem a decisão humana nem equivalem ao cronômetro de celular pedido no manual.

## Quem fez o quê

**Arthur Inácio da Silva — aluno A — inashow:** atualizei `.github/workflows/pages.yml` para testar antes de publicar e gerar `status.html`; conferi que o pacote já era público, sem alterar sua visibilidade; testei v1 e v2, executei o rollback operacional e reverti o commit da porta para publicar v3. Testei a v3 e preparei este README. A variação usada foi `NOME_DUPLA="dupla-30"`, `MENSAGEM="Seja bem vindo a matrix!"` e `PORTA=5030`.

**Luan Baldessin Silva — aluno B — luanbaldessinsilva:** acrescentei ARG e ENV ao Dockerfile e criei `.github/workflows/publicar-imagem.yml`, corrigindo a formatação antes da publicação. Enviei a tag v1 e depois alterei a porta para 5031 no commit 8e01205, publicando v2 para simular a falha. No meu Codespace, testei as três versões, li os logs da porta errada, voltei operacionalmente para v1 e confirmei a correção da v3. Completei este parágrafo após atualizar o README do Arthur. A variação usada foi `NOME_DUPLA="dupla-30"`, `MENSAGEM="Seja bem vindo a matrix!"` e `PORTA=5030`.

## Comandos de execução

```bash
docker pull ghcr.io/inashow/projeto-devops-dupla-30:v3
docker rm -f api
docker run -d --name api -p 5030:5030 ghcr.io/inashow/projeto-devops-dupla-30:v3
curl http://localhost:5030/saude
curl http://localhost:5030/aluno
docker logs api
```

As versões v1, v2 e v3 foram preservadas. O status exibiu o commit de reversão 22c99c3 ao final do passo 10; depois dos commits deste README, ele passa a exibir o commit mais recente da main.

Atividade executada com apoio de IA para comandos, diagnóstico e organização dos registros.
