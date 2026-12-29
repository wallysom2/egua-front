# Levantamento funcional do Senior Code

Data: 29/12/2026. Base: branch `dev` de egua-front (`7ca8416`) e de egua-back (`021f81c`), com o mesmo código da `main`.

**62 funções: 31 prontas, 24 pela metade e 7 planejadas.**

- **PRONTA**: o fluxo está completo, da tela ao banco, e nenhum defeito impede o uso normal.
- **PELA METADE**: há código, mas falta uma parte ou um defeito quebra o fluxo.
- **PLANEJADA**: ainda não há implementação útil.

Tudo foi conferido por leitura do código. "Reproduzido" e "Testado" indicam execução local, com banco temporário e serviços simulados. Supabase, Groq e o ambiente publicado não foram testados. O status mede se a função se completa para quem usa as telas; não é uma auditoria técnica.

Caminhos: `F/` = egua-front/src, `B/` = egua-back/src, `S/` = egua-back/prisma.

| Área | Prontas | Pela metade | Planejadas | Total |
|---|---|---|---|---|
| Acesso e conta | 7 | 1 | 2 | 10 |
| Navegação | 2 | 0 | 0 | 2 |
| Conteúdos teóricos | 5 | 1 | 2 | 8 |
| Exercícios: cadastro | 1 | 8 | 0 | 9 |
| Estudo do aluno | 3 | 8 | 1 | 12 |
| Compilador | 1 | 2 | 0 | 3 |
| Turmas: professor | 7 | 4 | 1 | 12 |
| Turmas: aluno | 4 | 0 | 0 | 4 |
| Administração | 1 | 0 | 1 | 2 |
| **Total** | **31** | **24** | **7** | **62** |

## Acesso e conta

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| A01 | Criar conta com email, senha e perfil aluno ou professor | visitante | PRONTA | F/app/cadastro/page.tsx:80-85,326-327; F/contexts/AuthContext.tsx:104-134 | Não testado em execução com o Supabase. |
| A02 | Orientar a confirmação do email depois do cadastro | visitante | PELA METADE | F/app/cadastro/page.tsx:80-85; F/app/login/page.tsx:47-48 | O cadastro só diz "Redirecionando" e vai ao painel. Se a confirmação for exigida, a pessoa volta ao login sem explicação. Falta a tela "confira seu email" e o reenvio. |
| A03 | Aceitar o uso de dados no cadastro (LGPD) | visitante | PLANEJADA | F/app/cadastro/page.tsx:38-92 (formulário sem o recurso) | Falta tudo: texto, aceite e registro. |
| A04 | Entrar com email e senha | todos | PRONTA | F/app/login/page.tsx:35-62 | Ressalva: a caixa "Lembrar-me" não tem efeito (:203-213). Não testado em execução com o Supabase. |
| A05 | Entrar com Google | todos | PRONTA | F/app/login/page.tsx:64-79; F/contexts/AuthContext.tsx:139-156 | Ressalva: conta nova entra sempre como aluno, sem escolha de perfil. Não testado em execução. |
| A06 | Recuperar e redefinir a senha por email | todos | PRONTA | F/app/recuperar-senha/page.tsx:18-48; F/app/redefinir-senha/page.tsx:25-96 | Não testado em execução com o Supabase. |
| A07 | Sair da conta | todos | PRONTA | F/components/Header.tsx:156-167; F/contexts/AuthContext.tsx:161-166 | Ressalva: só na tela Gerenciar Usuários o botão leva a /logout, página que não existe (F/app/dashboard/usuarios/page.tsx:124). |
| A08 | Editar nome e foto do perfil | todos | PRONTA | F/app/dashboard/perfil/page.tsx:54-153 | Não testado em execução; o espaço de fotos no Supabase não foi conferido. |
| A09 | Preferências de acessibilidade e tamanho da fonte | todos | PLANEJADA | F/app/dashboard/perfil/page.tsx:54-153 (tela sem o recurso) | Falta tudo. |
| A10 | Tema claro e escuro | todos | PRONTA | F/components/ThemeToggle.tsx:37 | Ressalva: com o sistema já em escuro, o primeiro clique pode não mudar nada. |

## Navegação

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| N01 | Página inicial e página Sobre | visitante | PRONTA | F/app/page.tsx:24; F/app/sobre/page.tsx:119 | Ressalva: a página inicial promete "Projetos reais para seu portfólio" (F/app/page.tsx:103), que não existem no sistema. |
| N02 | Painel e telas conforme o perfil | todos | PRONTA | F/app/dashboard/page.tsx:35-76; F/middleware.ts:55-77 | Ressalva: no menu do celular, "Turmas" leva o professor à tela do aluno (F/components/Header.tsx:111-118). O cartão do painel leva à tela certa. |

## Conteúdos teóricos

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| C01 | Listar, buscar e filtrar conteúdos | todos | PRONTA | F/app/dashboard/conteudo/page.tsx:47-88; B/services/conteudo.service.ts:4-10 | — |
| C02 | Ler conteúdo | todos | PRONTA | F/app/dashboard/conteudo/[id]/page.tsx:37 | — |
| C03 | Criar conteúdo | professor, desenvolvedor | PRONTA | F/app/dashboard/conteudo/criar/page.tsx:299; B/services/conteudo.service.ts:12-22 | Ressalva: imagem só por link. |
| C04 | Editar conteúdo | professor, desenvolvedor | PRONTA | F/app/dashboard/conteudo/editar/[id]/page.tsx:55,119-126 | Ressalvas: ao salvar, a linguagem é sempre trocada para Égua; a janela de emojis existe, mas nenhum botão a abre (:496). |
| C05 | Excluir conteúdo | professor, desenvolvedor | PRONTA | F/app/dashboard/conteudo/page.tsx:90-100; B/services/conteudo.service.ts:20-22 | As questões ligadas ficam sem conteúdo de referência. |
| C06 | Documentação da linguagem Égua com exemplos | todos | PLANEJADA | F/app/dashboard/page.tsx:35-76 (painel sem essa área; nenhuma página em F/app) | Falta tudo. Hoje só daria para escrever como conteúdo comum. |
| C07 | Registrar conteúdos vistos | aluno | PLANEJADA | F/app/dashboard/conteudo/[id]/page.tsx:37 (só lê); S/schema.prisma:17-27 | Falta tudo: campo, rota e envio. |
| C08 | Cadastrar linguagens de programação | professor | PELA METADE | B/routes/linguagem.routes.ts:17-19 | O servidor tem criar, editar e excluir, mas não há tela. |

## Exercícios: cadastro

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| E01 | Criar questão de quiz ou de programação | professor, desenvolvedor | PELA METADE | F/components/CriarQuestao.tsx:219-247,478; F/app/dashboard/exercicios/[id]/questoes/page.tsx:263-273; F/app/dashboard/licoes/criar/questao/page.tsx:79-82 | O formulário salva, mas o link só aparece quando a lista de questões disponíveis está vazia. A questão criada não é ligada ao exercício e a pessoa cai em outra tela. O quiz tem sempre 4 alternativas. |
| E02 | Criar exercício já com questões | professor, desenvolvedor | PELA METADE | F/app/dashboard/licoes/criar/exercicio/page.tsx:104; F/app/dashboard/licoes/page.tsx:401 | Salva, mas a tela só abre pela lista de lições (E08), que não está em nenhum menu. |
| E03 | Editar exercício e suas questões | professor, desenvolvedor | PELA METADE | F/app/dashboard/licoes/editar/[id]/page.tsx:182,247,692; B/services/exercicio.service.ts:124-154 | Só abre pela lista sem link (E08). Questão de quiz criada na própria tela reabre sem a alternativa correta marcada. |
| E04 | Adicionar e remover questões de um exercício | professor, desenvolvedor | PRONTA | F/app/dashboard/exercicios/[id]/questoes/page.tsx:92,108; F/app/dashboard/turmas/[id]/trilha/page.tsx:439; B/services/exercicio.service.ts:51-95 | — |
| E05 | Excluir exercício | professor, desenvolvedor | PELA METADE | B/services/exercicio.service.ts:156-180; S/schema.prisma:208; F/app/dashboard/licoes/page.tsx:156-179 | Reproduzido: dá erro 500 se o exercício estiver em uma trilha, mesmo que o módulo já tenha sido removido. Só funciona depois de remover a lição. |
| E06 | Excluir questão | professor, desenvolvedor | PELA METADE | B/services/questao.service.ts:58-60 | Existe no servidor, sem tela. Falha se a questão estiver em algum exercício. |
| E07 | Descrição, tipo e dificuldade do exercício | professor, desenvolvedor | PELA METADE | F/app/dashboard/turmas/[id]/trilha/page.tsx:235-241; B/services/exercicio.service.ts:100-103; S/schema.prisma:29-40 | Reproduzido: os três campos são preenchidos na tela e descartados, porque não há colunas no banco. |
| E08 | Lista de lições com filtro por tipo e situação | todos | PELA METADE | F/app/dashboard/licoes/page.tsx:85-86,138-141,206-210 | Nenhum menu ou cartão leva até ela. O tipo aparece sempre como "Prático", o filtro Quiz fica vazio e a situação nunca é mostrada. |
| E09 | Lição de texto livre | professor, aluno | PELA METADE | F/app/dashboard/turmas/[id]/trilha/page.tsx:658; F/app/dashboard/licoes/[id]/components/QuestaoTextoLivre.tsx:10; S/schema.prisma:254-257 | A opção aparece ao criar a lição, mas o banco só aceita quiz e programação. Faltam cadastro, envio e correção. |

## Estudo do aluno

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| S01 | Responder quiz e ver certo ou errado na hora | aluno | PRONTA | F/app/dashboard/licoes/[id]/page.tsx:240-255 | Ressalvas: o primeiro clique trava a resposta; o indicador de respondidas nunca marca a questão 1 (:140-147). |
| S02 | Ver o total de acertos ao terminar | aluno | PELA METADE | F/app/dashboard/licoes/[id]/page.tsx:472; S/schema.prisma:29-40 | Os números só apareceriam se o servidor devolvesse o tipo do exercício, o que nunca acontece. |
| S03 | Explicação curta em cada questão | aluno | PLANEJADA | S/schema.prisma:84-98 (questão sem o campo) | Falta tudo: campo, cadastro e exibição. |
| S04 | Guardar as respostas do quiz | aluno | PELA METADE | F/app/dashboard/licoes/[id]/page.tsx:205-208; B/controllers/exercicio.controller.ts:102-142 | A tela envia as respostas, mas o servidor só marca o exercício como concluído. Na trilha, as respostas nem são enviadas. |
| S05 | Exercício de programação: enunciado, código, execução, envio e reenvio | aluno | PRONTA | F/app/dashboard/licoes/[id]/components/ExercicioProgramacao.tsx:40,55,103; B/controllers/userResposta.controller.ts:57-91 | Ressalva: com duas ou mais questões de programação, o código e o parecer da anterior continuam na tela (F/app/dashboard/licoes/[id]/page.tsx:229-236). Programas com leia() seguem o item K02. |
| S06 | Receber o parecer da IA sobre o código | aluno | PRONTA | F/hooks/useAnaliseGemini.ts:48; B/services/groq.service.ts:21-56; B/controllers/userResposta.controller.ts:262-314 | Testado com IA simulada; o Groq real não foi testado. Ressalva: a instrução dada à IA pede para mostrar o código corrigido, contra a regra de orientar sem entregar a solução (B/services/groq.service.ts:195-206). |
| S07 | Tratar falha da IA e revisar manualmente | aluno, professor | PELA METADE | B/services/groq.service.ts:56-70,254-265; B/controllers/userResposta.controller.ts:326-345 | Reproduzido: se a IA falha, a resposta é gravada como reprovada e o aluno lê que o código "precisa de ajustes". A revisão manual citada no texto não existe. |
| S08 | Critérios e nota da avaliação da IA | aluno, professor | PELA METADE | B/controllers/userResposta.controller.ts:294-308,355-360,380-395; F/app/dashboard/licoes/[id]/components/AnaliseGemini.tsx:159-195 | Reproduzido: resposta aprovada fica com média 0. A nota e os critérios não chegam à tela, e não há tela para cadastrar critérios. |
| S09 | Avaliação da IA contar na conclusão da lição | aluno | PELA METADE | F/app/dashboard/licoes/[id]/page.tsx:181-190; B/controllers/userExercicio.controller.ts:198-313 | Lição só de programação conclui com 0 ponto e 0 XP mesmo aprovada, e conclui sem envio. A conclusão automática do servidor não tem tela e falha depois de um reenvio. |
| S10 | Concluir lição da trilha e liberar a próxima | aluno | PELA METADE | F/app/dashboard/licoes/[id]/page.tsx:190,199-202,215-217; B/schema/turma.schema.ts:64 | Reproduzido: nota quebrada é recusada (por exemplo, 1 ou 2 acertos em 3). A tela diz "Exercício Concluído!", nada é salvo e a próxima lição segue bloqueada. Lição sem questões também não pode ser concluída (:417). |
| S11 | Área simplificada do aluno (/aluno) | aluno | PELA METADE | F/app/aluno/licoes/[id]/page.tsx:259,265,275; B/app.ts:63 | Reproduzido: as rotas /user-exercicio não existem (404), então a conclusão nunca é salva. Nenhum menu leva a essa área. |
| S12 | Resumo e histórico de exercícios do aluno | aluno | PELA METADE | B/routes/userExercicio.routes.ts:21-27; B/controllers/userResposta.controller.ts:223-259 | O servidor responde, mas nenhuma tela usa. |

## Compilador

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| K01 | Escrever e executar código Égua no compilador livre | todos | PRONTA | F/app/dashboard/compilador/page.tsx:22-35; F/lib/delegua.ts:31-105 | Testado: escreva, se/senao, para e funcao. Roda no navegador, sem IA. Ressalva: não há limite de tempo para laço infinito. |
| K02 | Programas que pedem dados com leia() | todos | PELA METADE | F/lib/delegua.ts:55-60 | Reproduzido: qualquer leia() nunca termina e a tela fica em execução. Falta um campo de entrada. |
| K03 | Mensagens de erro do código | todos | PELA METADE | F/lib/delegua.ts:67-70,88-102; F/hooks/useEguaCompiler.ts:41-45 | Reproduzido: erro na linha 5 aparece como linha 2, e o erro sintático sai sem linha nem motivo. No editor dos exercícios, qualquer saída com a palavra "erro" é tratada como falha. |

## Turmas: professor

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| T01 | Criar turma com código de acesso | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/criar/page.tsx:30; B/services/turma.service.ts:313-333 | Ressalva: a descrição da turma existe no banco, mas não há campo na tela. |
| T02 | Listar e abrir turmas e copiar o código | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/page.tsx:74-91,133; B/services/turma.service.ts:338-406 | — |
| T03 | Renomear turma | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/[id]/page.tsx:177; B/services/turma.service.ts:413-456 | — |
| T04 | Excluir turma | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/[id]/page.tsx:128; B/services/turma.service.ts:462-485 | Ressalvas: o texto diz "permanentemente", mas a turma só é desativada; o professor dono recebe erro se ela for a turma padrão. |
| T05 | Definir a turma padrão (trilha inicial) | desenvolvedor | PRONTA | F/app/dashboard/turmas/[id]/page.tsx:151; B/services/turma.service.ts:174-194 | — |
| T06 | Gestão compartilhada da turma padrão | professor, desenvolvedor | PELA METADE | B/services/turma.service.ts:397-399,429-436; F/app/dashboard/turmas/[id]/page.tsx:201 | A edição compartilhada está prevista no servidor, mas a turma não aparece na lista nem abre para quem não é o dono. |
| T07 | Entrar na turma pelo QR Code | professor, aluno | PELA METADE | F/app/dashboard/turmas/page.tsx:312-314; F/middleware.ts:60-65; F/app/dashboard/entrar-turma/page.tsx:44-50 | Reproduzido no redirecionamento: funciona para quem já entrou; sem login, o código se perde e precisa ser digitado. |
| T08 | Ver alunos e seu progresso e remover aluno | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/[id]/alunos/page.tsx:74,97; B/services/turma.service.ts:620-747 | Ressalvas: depois de remover um módulo já feito, o percentual passa de 100% (reproduzido: 300%); aluno removido da turma padrão volta ao abrir Minhas Turmas. Os números dependem de S10. |
| T09 | Ver as respostas de cada aluno | professor | PLANEJADA | F/app/dashboard/turmas/[id]/alunos/page.tsx:72-114 (tela sem o recurso) | Falta tudo: rota para o professor e tela. |
| T10 | Exercícios avulsos da turma | professor, aluno | PELA METADE | F/app/dashboard/turmas/[id]/exercicios/page.tsx:79,111,146; F/app/dashboard/turma/[id]/page.tsx:75; B/services/turma.service.ts:756-880 | A tela do professor não tem link de entrada, e o aluno não tem onde ver esses exercícios. |
| T11 | Montar a trilha: módulos e lições | professor, desenvolvedor | PRONTA | F/app/dashboard/turmas/[id]/trilha/page.tsx:144-264; B/services/turma.service.ts:889-1156 | Ressalvas: não edita lição pronta nem reaproveita exercício existente; toda lição nasce sem questões. |
| T12 | XP por módulo concluído | professor, aluno | PELA METADE | F/app/dashboard/turmas/[id]/trilha/page.tsx:157; B/services/turma.service.ts:1240,1303-1305 | Cadastrado e exibido, mas nunca somado ao aluno. |

## Turmas: aluno

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| U01 | Entrar em turma digitando o código | aluno | PRONTA | F/app/dashboard/entrar-turma/page.tsx:52-86; B/services/turma.service.ts:494-552 | — |
| U02 | Ver minhas turmas com progresso | aluno | PRONTA | F/app/dashboard/minhas-turmas/page.tsx:80; B/services/turma.service.ts:557-615 | Ressalva: o percentual pode passar de 100% depois que um módulo já feito é removido. |
| U03 | Inscrição automática na trilha inicial | aluno | PRONTA | F/app/dashboard/minhas-turmas/page.tsx:62-77; B/services/turma.service.ts:200-247 | Ressalva: só acontece quando a pessoa abre Minhas Turmas. |
| U04 | Ver a trilha com lições em ordem, progresso e XP | aluno | PRONTA | F/app/dashboard/turma/[id]/page.tsx:75,95-119,319; B/services/turma.service.ts:1165-1261 | A tela funciona; o avanço depende de S10. |

## Administração

| Id | Função | Perfil | Status | Evidência | O que falta ou ressalva |
|---|---|---|---|---|---|
| G01 | Listar, buscar, mudar perfil e excluir usuários | desenvolvedor | PRONTA | F/app/dashboard/usuarios/page.tsx:52-96; B/services/supabase.service.ts:59-61 | Ressalva: só a primeira página de usuários é pedida, sem aviso. O limite de 50 é o esperado, mas não foi confirmado em execução. A busca só alcança os carregados. |
| G02 | Desativar usuário sem excluir | desenvolvedor | PLANEJADA | S/schema.prisma:128-136 | Só existe a tabela com o campo "ativo"; nada a usa. |

## Requisitos funcionais

Os requisitos vêm do rascunho de levantamento de requisitos de dezembro de 2026, ainda não aprovado pelo grupo. RF04, RF10, RF16, RF17 e RF18 são sugestões a confirmar.

| RF | Requisito | Status | Itens | Observação |
|---|---|---|---|---|
| RF01 | Criar conta | PRONTA | A01 | Cadastro completo. |
| RF02 | Login e funcionalidades conforme o perfil | PRONTA | A04, A05, N02 | Telas por perfil; atalho Turmas errado no menu do celular do professor. |
| RF03 | Confirmar email; recuperar e alterar senha | PELA METADE | A02, A06 | A senha está pronta; falta orientar a confirmação do email. |
| RF04 | Editar perfil | PELA METADE | A08, A09 | Nome e foto prontos; faltam as preferências de acessibilidade. |
| RF05 | Acessar conteúdos teóricos | PRONTA | C01, C02 | — |
| RF06 | Documentação da Égua com exemplos | PLANEJADA | C06 | — |
| RF07 | Professor cadastra e edita conteúdos | PRONTA | C03, C04, C05 | — |
| RF08 | Professor cadastra e edita quizzes | PELA METADE | E01, E02, E03 | O formulário funciona; o caminho até ele é quebrado. |
| RF09 | Aluno responde quizzes | PRONTA | S01 | Responder funciona; salvar a conclusão é o item S10. |
| RF10 | Acerto por questão com explicação curta | PELA METADE | S01, S03 | Mostra certo ou errado; falta a explicação. |
| RF11 | Professor cadastra e edita exercícios práticos | PELA METADE | E01, E02, E03, E07 | Mesmo problema de caminho; a descrição se perde. |
| RF12 | Enunciado, código, compilação e saída | PRONTA | S05, K01 | Com ressalvas K02 e K03. |
| RF13 | IA avalia e orienta | PRONTA | S06 | Não testado com o Groq real; falha da IA é o item S07. |
| RF14 | Corrigir e reenviar | PRONTA | S05 | — |
| RF15 | Compilador livre | PRONTA | K01 | Com ressalvas K02 e K03. |
| RF16 | Registrar progresso | PELA METADE | C07, S04, S10 | Conteúdos vistos não são registrados; quizzes, só em parte. |
| RF17 | Professor vê o progresso dos alunos | PRONTA | T08 | Com ressalva no percentual. |
| RF18 | Trilhas em ordem de dificuldade | PELA METADE | T11, U04, E07, S10 | Há ordem definida pelo professor, mas a dificuldade não é gravada e o avanço pode travar. |

18 requisitos: 10 prontos, 7 pela metade e 1 planejado.

## Código sem uso

**Front**

- Arquivos que nenhuma tela usa: `F/components/Tooltip.tsx`, `F/utils/exercicioPraticoProcessor.ts`, `F/types/turma.ts` e `F/app/dashboard/licoes/[id]/components/DebugAnalise.tsx`.
- `apiRequest` e `API_TIMEOUT` em `F/config/api.ts:12,29`; `inferirTipoExercicio` em `F/app/dashboard/licoes/page.tsx:37`.
- Janelas de exclusão que nunca abrem: `F/app/dashboard/turmas/page.tsx:93,345-399` e `F/app/dashboard/licoes/[id]/page.tsx:543-599`.
- Exclusão nunca acionada na leitura do conteúdo: `F/app/dashboard/conteudo/[id]/page.tsx:48-55`.
- Pacotes sem uso em `F/`: `axios`, `lodash` e `daisyui`.
- Páginas sem link de entrada: `/aluno`, `/dashboard/licoes` e `/dashboard/turmas/[id]/exercicios`.

**Back**

- Login próprio antigo e emails próprios, trocados pelo Supabase: `B/controllers/auth.controller.ts`, `B/services/auth.service.ts`, `B/services/google-auth.service.ts` e `B/services/email.service.ts`.
- Modelos sem uso no banco: `app` e `usuario_perfil` (`S/schema.prisma:10-15,128-136`).
- Campo `obrigatorio` dos exercícios avulsos, gravado e sem efeito.
- Pacotes nunca importados: `axios`, `mysql2` e `ts-node-dev`. Variável `GEMINI_API_KEY` sem uso.
