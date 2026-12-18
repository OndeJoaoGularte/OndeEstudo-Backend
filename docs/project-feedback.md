# Feedback de engenharia — Onde Estudo?

**Para:** João Gularte  
**Escopo:** repositórios `OndeEstudo-Backend` (`master`) e `OndeEstudo-Frontend` (`main`), com checagens da API e do site em produção.  
**Data:** 18 dez 2026 (America/Sao_Paulo).  
**Método:** leitura do código, histórico Git, contratos HTTP públicos e navegação no frontend publicado.

O produto já tem uma espinha dorsal clara. O próximo passo é fechar o ciclo de estudo, endurecer segurança e tratar o ambiente publicado como produção.

---

## 1. O que o produto faz e como os dois repositórios se encaixam

Onde Estudo? é uma plataforma pessoal de estudos, inspirada na W3Schools e voltada ao currículo brasileiro. A proposta dos READMEs é organizar o conteúdo em **matéria → série → unidade → aula**, com autenticação, área administrativa e espaço no modelo para blocos de aula (texto, vídeo, quiz, recurso), progresso e feedback.

Os dois repositórios são um SPA e uma API REST separados:

- O backend é Express 5 + TypeScript + TypeORM + PostgreSQL. Expõe cadastro/login, CRUD de conteúdo, estatísticas de admin e o modelo de domínio. Sobe em `src/server.ts`, registra rotas em `src/routes/index.routes.ts` e persiste via `src/data-source.ts`.
- O frontend é React 19 + Vite + TanStack Router + TanStack Query + Zustand + Axios + Tailwind/DaisyUI. Consome a API em `src/lib/api.ts`, com `baseURL` fixa em `https://onde-estudo-backend.onrender.com`. O site publicado em `https://onde-estudo-frontend.vercel.app` responde, e o rewrite de SPA está em `vercel.json`.

O encaixe atual cobre bem a **navegação do catálogo**:

| Superfície | Frontend | Backend |
|---|---|---|
| Home e menu de matérias | `src/routes/index.lazy.tsx`, `src/components/layout/header/Navbar.tsx` | `GET /subjects` |
| Página da matéria | `src/routes/materias/$subjectId.index.tsx` | `GET /subjects/:id` |
| Página da série | `src/routes/materias/$subjectId.$gradeId.index.tsx` | `GET /grades/:id` |
| Página da unidade | `src/routes/materias/$subjectId.$gradeId.$unitId.index.tsx` | `GET /units/:id` |
| Login / cadastro | `src/routes/_auth/login.tsx`, `src/routes/_auth/register.tsx` | `POST /login`, `POST /register` |
| Dashboard (parcial) | `src/routes/dashboard/index.tsx`, `materias.tsx`, `series.tsx` | `GET /admin/stats`, CRUD de subjects/grades |

O ciclo de estudo **para na porta da aula**. A rota da aula em `src/routes/materias/$subjectId.$gradeId.$unitId.$lessonId.index.tsx` ainda renderiza o placeholder do TanStack Router. Em produção, o botão “Iniciar Aula” de Artes / 1º ano / Cores Primárias abre exatamente esse stub. Unidades, aulas e usuários no dashboard (`dashboard/unidades.tsx`, `dashboard/aulas.tsx`, `dashboard/usuarios.tsx`) também são placeholders. Entidades de progresso, matrícula, feedback e quiz existem no backend (`LessonProgress`, `UserEnrollmentSubject`, `LessonFeedback`, `QuizQuestion`) e nos tipos do frontend (`src/types/entities.ts`), mas ainda não há rotas HTTP nem telas que as usem.

Em produção, o catálogo já tem volume de estrutura e pouco conteúdo folha: **14 matérias, 168 séries, 5 unidades e 3 aulas**. As 14 matérias estão com `longDescription` vazio. As 168 séries estão com `stage = "Ensino Médio"` e `level = 0`, inclusive as que se chamam “1° Ano do Fundamental”. Só Artes tem unidades. Uma das 3 aulas tem blocos TEXT/VIDEO/QUIZ; o bloco QUIZ veio sem a chave `questions`.

---

## 2. O que está sólido

**Hierarquia de domínio coerente.** As entidades de conteúdo em `src/entities/content/` (`Subject`, `Grade`, `Unit`, `Lesson`) formam uma árvore legível, com UUID, `orderIndex`, timestamps e `onDelete: "CASCADE"` nos filhos. Isso casa com a navegação do frontend e com os breadcrumbs das páginas de matéria, série e unidade.

**Modelo de aula pensado além do CRUD mínimo.** `ContentBlock.ts` usa herança de tabela (`TEXT`, `VIDEO`, `RESOURCE`, `QUIZ`) e `QuizQuestion` guarda enunciado, opções, índice correto e guia de solução. `User`, `UserEnrollmentSubject` e `LessonProgress` antecipam matrícula e progresso. Para um projeto pessoal, o modelo já aponta para o produto certo, mesmo com as APIs ainda ausentes.

**Camadas no backend, com responsabilidade reconhecível.** Rotas, controllers, services, entities e middleware estão separados. `AuthService` faz hash com bcrypt (custo 10), remove `password` da resposta e emite JWT com expiração de 1 dia. Login devolve a mesma mensagem para e-mail inexistente e senha errada. `GET /admin/stats` e as escritas de conteúdo exigem token; em produção, `GET /admin/stats` sem autenticação respondeu 401.

**Leituras aninhadas alinhadas às telas.** `SubjectService.getById` carrega séries, unidades e aulas; `UnitService.getById` carrega `lessons.contentBlocks`. O frontend usa isso: a página da unidade alimenta `LessonCard` e `UnitSidebar` com os blocos. Em produção, a página de Cores Primárias listou as 3 aulas e marcou a primeira como pronta para iniciar.

**Frontend com stack atual e contratos tipados.** TanStack Router file-based, Query com `staleTime` de 5 minutos (`src/lib/query-client.ts`), interceptor Axios que injeta `Bearer` a partir do Zustand (`src/lib/api.ts`), e `src/types/entities.ts` espelhando o domínio. As páginas de catálogo tratam loading, erro e estado vazio. A home publicada mostrou as 14 matérias, com Artes em “12 Séries | 5 Unidades” e as demais em “0 Unidades”. Os comentários no código explicam a intenção — útil para um projeto solo em evolução.

**Admin de matérias e séries já é usável.** `dashboard/materias.tsx` e `dashboard/series.tsx` fazem criar, editar e excluir, invalidam o cache da própria tela e pedem confirmação antes de apagar, avisando o efeito em cascata. O filtro de séries por matéria é um detalhe de produto bem colocado. O acesso a `/dashboard` sem sessão redireciona para `/login`.

**Documentação de entrada honesta.** Os READMEs dizem que o projeto está em andamento, descrevem a stack e ligam um repositório ao outro. O commit de deploy do backend passou a aceitar `DATABASE_URL` com SSL, o que é o mínimo para o Render.

**Deploy já existe e o contrato público responde.** Home, catálogo e rewrite de SPA estão no ar. A API pública de leitura funciona. Isso reduz o risco de o feedback ficar só no papel: dá para validar mudanças contra um ambiente real.

---

## 3. Riscos e lacunas, por impacto

### Crítico

**1. Segredos versionados em repositório público.**  
`OndeEstudo-Backend/.env` está rastreado pelo Git (`git ls-files` lista `.env`). O `.gitignore` do backend não ignora `.env` nem `dist/`. O repositório no GitHub é público. Qualquer pessoa com o histórico consegue ler credenciais de banco e o segredo JWT. Os valores não são reproduzidos aqui. Enquanto isso não for rotacionado e removido do histórico, o restante da segurança de autenticação fica comprometido: quem tem o segredo JWT pode emitir tokens válidos.

**2. Qualquer conta autenticada é administradora.**  
`authMiddleware` (`src/middlewares/authMiddleware.ts`) só verifica se o JWT é válido e grava `userId`. Não há papel em `User.ts`. As rotas de escrita e `GET /admin/stats` aceitam qualquer usuário logado. No frontend, `src/routes/dashboard.tsx` só checa `isLoggedIn`, e o menu de perfil em `Topbar.tsx` mostra “Painel de Controle” para qualquer sessão. Um cadastro público em `/register` basta para criar, editar ou apagar o catálogo.

**3. Fallback de JWT e ausência de falha segura.**  
Middleware e `AuthService` usam `process.env.JWT || "fallback_secret"`. Se a variável sumir no deploy, a API continua assinando e aceitando tokens com um segredo previsível. O certo é recusar subir sem o segredo.

### Alto

**4. O produto ainda não entrega a aula, e o contrato de quiz está incompleto.**  
A página da aula é um stub, confirmado no site publicado. `LessonService.getById` carrega `contentBlocks` e `feedbacks`, mas não `contentBlocks.questions`. Em produção, `GET /lessons/:id` devolveu o bloco QUIZ sem a chave `questions`. A listagem `GET /lessons` inclui `contentBlocks.questions`, porém o quiz existente veio com array vazio. `GET /units/:id` também devolve os blocos da aula sem `questions`. `QuizBlock.questions` em `ContentBlock.ts` não tem `cascade: true`, e `LessonService.create` instancia o quiz sem persistir questões de forma explícita. `LessonService.update` faz `merge` da aula e não trata blocos. Sem isso, o dashboard de aulas — quando existir — não consegue manter o conteúdo que o modelo já descreve.

**5. Respostas de quiz, se existirem, sairiam em endpoint público.**  
`QuizQuestion` inclui `correctOptionIndex` e `solutionGuide`. `GET /lessons` e qualquer leitura futura das questões não separam o que o aluno pode ver do gabarito. Hoje o array está vazio; o desenho da API já deixa o gabarito no payload de leitura pública.

**6. `synchronize: true` em produção e zero migrations.**  
`src/data-source.ts` liga `synchronize: true` e deixa `migrations: []`. O schema acompanha as entidades a cada boot. Isso acelera o começo e, em banco com dados reais, pode alterar ou perder colunas sem revisão. O deploy no Render herda esse comportamento.

**7. Mass assignment e validação rasa.**  
Creates e updates passam `req.body` direto para `repository.create` / `merge` (`SubjectService`, `GradeService`, `UnitService`, `LessonService`). Não há whitelist de campos, validação de e-mail, tamanho mínimo de senha, nem limite de `rating`. Um cliente pode enviar `id`, `createdAt`, relações aninhadas ou campos que a UI não mostra. `LessonService.create` tipa a entrada como `any`.

**8. Schema de série desalinhado do discurso BNCC, do formulário e do próprio nome da série.**  
`Grade` tem `stage` e `level`, com default Ensino Médio e 0. O formulário em `dashboard/series.tsx` envia só `name`, `subjectId` e `orderIndex`. Em produção, as 168 séries estão todas nesse default, inclusive séries cujo `name` é “1° Ano do Fundamental”. O README fala em alinhamento à BNCC, mas não há entidade de competência, habilidade ou código BNCC — só a hierarquia escolar.

**9. Frontend e backend divergem em tipos e payloads.**

- `Resource` no backend é `"link" | "book" | "article"` (`ContentBlock.ts`); no frontend é `"LINK" | "BOOK" | "ARTICLE"` (`entities.ts`).
- `Lesson.description` é obrigatório no backend e `string | null` no frontend.
- `Subject.shortDescription` / `longDescription` são nullable no backend; o frontend trata como `string`. O admin de matérias nem envia `longDescription`, e a página da matéria renderiza esse campo — hoje vazio nas 14 matérias. Em produção, a página de Artes mostra o título e segue direto para os cards.
- Blocos no backend não expõem `lessonId` no JSON lido; o tipo `BaseContentBlock` no frontend exige `lessonId`.
- `GET /subjects` devolve a árvore até aulas; a home só precisa de nome, descrição curta e séries. O payload atual (~50 KB) ainda é pequeno, mas o desenho não escala com o conteúdo.

**10. Sessão no browser sem tratamento de expiração.**  
O token fica no `localStorage` via persist do Zustand (`useAuthStore.ts`). Não há interceptor de 401 em `api.ts`. Depois de 1 dia, `isLoggedIn` continua verdadeiro, o dashboard abre, e as mutações falham. Logout é só local: o JWT segue válido até expirar. Não há refresh token nem revogação.

### Médio

**11. Superfície HTTP aberta e erros internos vazando.**  
`app.use(cors())` em `src/server.ts` responde `Access-Control-Allow-Origin: *` (confirmado em produção). Não há Helmet, rate limit em login/register, nem limite explícito de `express.json()`. Controllers devolvem `error.message` ao cliente. Listagens usam status 404 no `catch`, o que mistura “não encontrado” com falha de servidor. `AuthController.register` devolve 400 até para e-mail já cadastrado.

**12. SSL do banco com verificação desligada.**  
Com `DATABASE_URL`, `ssl: { rejectUnauthorized: false }`. Isso facilita o deploy gerenciado e abre espaço para MITM na conexão com o Postgres.

**13. Cache do React Query inconsistente após mutação.**  
Home e navbar usam `queryKey: ['subjects']`. O dashboard usa `['dashboard-subjects']` e `['dashboard-grades']` e só invalida essas chaves. Com `staleTime` de 5 minutos, criar uma matéria no admin pode não atualizar a home na mesma sessão.

**14. Progresso fictício na UI.**  
`GradeCard.tsx` e `UnitCard.tsx` atribuem progresso com `progressStates = [100, 75, 50, 25, 0]` conforme o índice. O aluno vê conclusão que o backend não calculou. `LessonProgress` existe e não é consultado. Botões “Realizar Teste” e “Avaliação da Unidade” não têm handler. Em `LessonCard.tsx`, o botão “Em Breve” continua sendo um link para a aula.

**15. Autorização e UX do dashboard incompletas no cliente.**  
A sidebar some abaixo de `md` (`DashboardSidebar.tsx`) e não há navegação alternativa. Exclusões não tratam `onError`. O layout raiz (`__root.tsx`) sempre monta Header e Footer, inclusive em login/registro, que já têm layout próprio de tela cheia (`_auth.tsx`). Em produção, `/login` aparece com a navbar de matérias por cima do layout de autenticação.

**16. Operação frágil.**  
Não há health check (`GET /` em produção deu 404). Falha ao conectar o banco só faz `console.log` em `server.ts`; o processo não encerra com código de erro. Não há `engines` no `package.json`, CI, nem `.env.example`. O frontend não usa `import.meta.env`: a URL da API está hardcoded, então desenvolvimento local aponta para produção. O dashboard rotula a contagem de usuários como “Alunos”, embora `AdminService` conte todas as contas.

**17. Testes inexistentes.**  
O script de teste do backend é um `exit 1`. O histórico tem o commit `testes realizados`, com exports do Thunder Client, e em seguida `testes apagados`. Não há Jest, Vitest, Supertest nem testes de frontend. Qualquer regressão de auth, cascade ou contrato aninhado depende de clique manual.

**18. Integridade de dados ainda não exigida pelo banco.**  
Só `User.email` é `unique`. Não há unique em `(userId, lessonId)` para progresso, nem em `(userId, subjectId)` para matrícula, nem faixa para `rating`. `LessonFeedback.userId` não tem relação com `User`. Isso ainda não quebra a API atual, porque essas rotas não existem; quebra quando progresso e feedback forem ligados.

### Baixo, mas visível

**19. UI promete fluxos que o código não implementa.**  
Busca no `Topbar` não filtra nada (`passos.txt` ainda lista “barra de pesquisa funcional”). “Esqueceu sua senha?” aponta para `#`. Perfil, configurações, mensagens e notificações não têm rota. Rodapé lista progresso, planos, termos e privacidade, todos para `/`. Fonte: `index.html` carrega Source Sans 3; `main.css` define Nunito, que não é carregada. A classe `hide-scrollbar` é usada e não está definida em `main.css`.

**20. Duplicação e tipagem frouxa.**  
Controllers de conteúdo são quase cópias. `(req as any).userId` e `error: any` aparecem no backend. `strictPropertyInitialization` está desligado. O backend usa CommonJS/`es2016`; o frontend, toolchain bem mais nova. Isso não impede o produto, mas aumenta o atrito quando os dois lados evoluírem juntos.

**21. Cascade de remoção de quiz.**  
`Lesson` faz cascade em `contentBlocks`, e `QuizQuestion` tem `onDelete: "CASCADE"` no bloco. `QuizBlock.questions` não declara cascade. Com questões reais, apagar aula pelo ORM pode falhar ou depender só do cascade do Postgres. Hoje não há questões em produção, então o risco ainda não se manifestou.

**22. Lacunas menores do frontend, confirmadas no código.**  
A grade de séries em `$subjectId.index.tsx` mapeia `subject.grades` sem ordenar por `orderIndex`; a sidebar da mesma página ordena. Usuário já logado ainda abre `/login` e `/register`, porque `_auth.tsx` não redireciona. O fallback de erro do cadastro usa a frase de login (“Email ou senha incorretos.”). Stats e listas do dashboard tratam falha de GET como zero ou catálogo vazio. Um delete em andamento desabilita o botão de excluir de todos os cards. Sidebars de estudo somem abaixo de `lg` e a do dashboard abaixo de `md`, sem menu substituto. `passos.txt` pedia modal de tema; a UI tem dropdown DaisyUI. Classes `animate-in` / `fade-in` estão no markup, mas `tailwindcss-animate` não está no `package.json`. `z-9` e `z-1` não são utilitários padrão do Tailwind. `ProgressIcon` limita o valor para o ramo de 100%, mas usa o `progress` bruto no `strokeDashoffset`.

**23. Lacunas menores do backend, confirmadas no código.**  
`GradeService.create`, `UnitService.create` e `LessonService.create` reescrevem qualquer falha de `save` como erro de chave estrangeira, então um `name`/`title` ausente parece `subjectId`/`gradeId`/`unitId` inválido. `GET /grades` ordena só por `orderIndex` global, misturando séries de matérias diferentes. `SubjectService.getById` ordena séries, mas não unidades nem aulas; `GradeService.getById` ordena unidades, mas não aulas; `UnitService.getById` ordena aulas, mas não blocos. `req.userId` é gravado no middleware e nunca lido. `User.password` não usa `select: false`. `GET /lessons` é público e já inclui `feedbacks` com `userId` e comentário. Várias entidades declaram o FK escalar (`subjectId`, `gradeId`, `unitId`) e o `ManyToOne` correspondente sem `@JoinColumn`, o que com `synchronize: true` pode gerar coluna duplicada ou relação dessincronizada. Login com corpo incompleto devolve 401 em vez de 400. `.gitignore` ignora `build/`, mas não `dist/`. `@types/bcryptjs` está na v2 enquanto `bcryptjs` está na v3.

---

## 4. Recomendações priorizadas

Lista curta, na ordem em que eu atacaria.

1. **Tratar o vazamento de segredo como incidente.** Tirar `.env` do Git e do histórico público, rotacionar senha do banco e o segredo JWT, ignorar `.env` e `dist/` no `.gitignore`, publicar `.env.example` sem valores. Enquanto o repositório for público, assumir que as credenciais atuais já foram expostas.

2. **Fechar autenticação de verdade.** Recusar boot sem `JWT`. Incluir papel no usuário (ou uma allowlist de admin). Exigir admin nas escritas de conteúdo e em `/admin/stats`. No frontend, o `beforeLoad` do dashboard precisa da mesma regra. Rate limit em `/login` e `/register`. CORS restrito à origem do frontend (e localhost em dev).

3. **Parar `synchronize: true` e passar a migrations.** Gerar o schema atual como baseline, desligar synchronize fora de desenvolvimento local, e revisar qualquer mudança de entidade antes de ir ao Render.

4. **Completar o contrato da aula antes de polir outras telas.** `GET /lessons/:id` (e `GET /units/:id`) precisam devolver questões de quiz **sem** `correctOptionIndex` e `solutionGuide` para o aluno. A correção fica num endpoint autenticado. Em seguida, implementar a página da aula e o CRUD de unidades/aulas no dashboard, inclusive update de blocos. Sem isso, o catálogo navega até um beco.

5. **Validar entrada e alinhar o contrato.** Whitelist de campos no create/update; DTOs simples (Zod ou equivalente) para auth e conteúdo. Unificar enums (`RESOURCE`), nulabilidade e campos que o admin realmente grava (`longDescription`, `stage`, `level`). Invalidar `['subjects']`, `['subject', id]`, `['grades']` etc. depois das mutações. Trocar a `baseURL` hardcoded por variável de ambiente.

6. **Tirar o progresso falso e ligar o que o modelo já tem.** Remover `progressStates` mockados ou escondê-los até existir `GET` de progresso. Só então implementar `LessonProgress`, matrícula e feedback, com unique constraints.

7. **Uma rede mínima de testes e de operação.** Testes de API para register/login, 401 nas escritas, create de série com `subjectId` inválido, e leitura de aula com quiz. Health check. Encerrar o processo se o banco não conectar. CI que rode `tsc` nos dois lados e o lint do frontend.

8. **Limpar a UI que promete demais.** Esconder ou desligar busca, recuperar senha, perfil, notificações e links institucionais até existirem. Tirar Header/Footer das rotas de autenticação. Isso reduz a sensação de produto quebrado enquanto o núcleo (aula + admin + auth) fecha.

---

## 5. O que foi verificado em produção nesta revisão

- `GET /subjects` respondeu 200 com 14 matérias, 168 séries, 5 unidades e 3 aulas; payload em torno de 50 KB.
- Todas as 14 matérias estão com `longDescription` vazio; as 168 séries estão com `stage = "Ensino Médio"` e `level = 0`.
- `GET /lessons` listou 3 aulas; só “O que são Cores Primárias?” tem blocos TEXT/VIDEO/QUIZ, e o quiz veio com `questions` vazio.
- `GET /lessons/:id` e `GET /units/:id` devolveram o bloco QUIZ sem a chave `questions`.
- `GET /` respondeu 404; `GET /admin/stats` sem token respondeu 401; CORS respondeu `*`.
- O frontend em `https://onde-estudo-frontend.vercel.app` carregou a home, a página de Artes, a unidade Cores Primárias e o stub da aula. `/dashboard` sem sessão redirecionou para `/login`. `/login` montou header e navbar de matérias junto do layout de autenticação.

## 6. O que não deu para verificar só com os repositórios

- **Se as credenciais do `.env` commitado ainda são as de produção.** O arquivo está no Git; os valores não foram usados nem reproduzidos. A rotação deve acontecer de qualquer forma.
- **Configuração real do Render e do Postgres** (plano, backups, connection pooling, se `JWT` e `DATABASE_URL` estão definidos no painel).
- **Comportamento autenticado em produção.** Não houve login nem escrita. Só leituras públicas, 401 em `/admin/stats` sem token, CORS `*`, e o formato de algumas respostas.
- **Se `repository.remove` dispara o cascade do Postgres em todos os deletes do dashboard.**
- **Conteúdo pedagógico e alinhamento real à BNCC.** Há títulos e uma aula com blocos; não há no código um mapeamento BNCC para julgar.
- **Origem das 168 séries e das 14 matérias** (seed manual, SQL, uso do admin).
- **Persistência do tema DaisyUI** entre recarregamentos.

---

## Veredito

O Onde Estudo? já é um catálogo navegável, com domínio educacional bem encaminhado, autenticação básica funcionando e um frontend moderno o bastante para evoluir. O ponto fraco agora é de produto e de produção ao mesmo tempo: a aula não abre, qualquer usuário logado administra o conteúdo, o schema muda sozinho no boot, e o repositório público do backend versiona o `.env`. Fechar esses quatro pontos vale mais do que acrescentar telas novas em cima do mesmo alicerce.
