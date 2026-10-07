EcoTech

## 2. Contexto e propósito do projeto
O EcoTech nasceu como Trabalho de Conclusão de Curso (TCC) e foi inicialmente construído com tecnologias nativas de desenvolvimento web — JavaScript, HTML, CSS e PHP — sem frameworks ou bibliotecas de terceiros. A decisão agora é reconstruir o sistema do zero, de forma organizada, protegida e sólida para evoluir, usando Laravel (PHP) no backend e React no frontend.

O propósito central do projeto é incentivar a doação de material eletrônico para quem realmente precisa, prevenindo que o lixo eletrônico seja descartado de forma incorreta na natureza. Além da doação direta entre pessoas, a plataforma também orienta o público: recomenda boas práticas de cuidado com aparelhos eletrônicos, traz referências de qualidade, e indica instituições locais para quem prefere doar presencialmente.

## 3. Público-alvo
Diferente do desenho inicial (restrito a estudantes e professores de universidades), o sistema passa a ser genérico: qualquer pessoa pode se cadastrar para doar ou favoritar itens, independentemente de vínculo com uma instituição de ensino. O campo “Escola” no cadastro torna-se opcional, refletindo esse público mais amplo.

## 4. Visão geral das telas (atualizada)
Tela	O que faz
Home	Landing pública com a frase-chave do projeto e botões de Entrar / Cadastrar.
Login	Entrar com E-mail ou CPF + senha.
Cadastro	Usuário/senha, nome completo, telefones (obrigatório), CPF (obrigatório), estado, cidade, endereço, bairro, CEP (opcionais). Campo “Escola” opcional.
Explorar (Explore)	Busca por peça + grade de itens disponíveis; cada card mostra foto, nome, descrição curta e o nome de quem doou.
Detalhes da Peça (modal)	Tipo, descrição, estoque, contato do doador (telefone sempre visível; endereço só se o doador permitir no anúncio) e botão “Favoritar”.
Perfil > Favoritos	Lista dos itens que o usuário marcou como favorito.
Perfil > Favoritos > Detalhe	Ver item favoritado; botões “Remover dos favoritos” e “Fazer Pedido” (ação sempre manual e separada).
Perfil > Pedidos	Lista dos pedidos feitos pelo usuário, com código e status (Pendente / Entregue / Cancelado).
Perfil > Pedidos > Detalhe	Status do pedido; telefone sempre visível; botões “Bate Papo” (chat interno) e “Entrar em Contato” (WhatsApp).
Perfil > Meus Pontos	Saldo de pontos de reputação acumulados pelas doações concluídas.
Perfil > Doações > Registrados	CRUD dos itens que o usuário doou: novo, editar, excluir, com quantidade em estoque.
Perfil > Doações > Doações	Pedidos recebidos para os itens doados pelo usuário, com status.
Perfil > Doações > Cadastrar / Editar peça	Formulário: Nome, Tipo (lista fixa de categorias), Descrição, Quantidade em estoque, Imagem, e opção de permitir exibir o endereço de retirada neste anúncio.
Perfil > Doações > Ver pedido	Doador altera status do pedido (ao marcar “Entregue”, ganha pontos — mantidos mesmo se o pedido for contestado depois), cancela, ou abre chat/WhatsApp.
Chat	Conversa 1:1 entre doador e interessado, com histórico de mensagens.
Boas Práticas / Instituições Parceiras	Página pública (sem login): dicas de cuidado com eletrônicos e diretório de instituições locais que recebem doações.
Painel Administrativo	Área restrita: moderação de itens publicados, gestão de instituições parceiras e tratamento de usuários denunciados.

## 5. Fluxo de uso atualizado
    • Usuário cria conta; CPF e telefone são obrigatórios, endereço completo e “Escola” são opcionais.
    • Na tela Explorar, busca ou navega pelos itens disponíveis; cada card mostra o nome de quem doou.
    • Abre o modal de detalhes do item e clica em “Favoritar”.
    • Na aba Favoritos do próprio perfil, revisita o item e, de forma manual e separada, clica em “Fazer Pedido” — isso nunca acontece automaticamente ao favoritar.
    • O pedido aparece na aba Pedidos com status Pendente, evoluindo para Entregue ou Cancelado.
    • Nas telas de pedido, o telefone do contato aparece sempre como texto; o endereço só aparece se o doador tiver permitido isso ao cadastrar o item.
    • Quando o doador marca o pedido como “Entregue”, ele recebe pontos de reputação, visíveis na tela “Meus Pontos” — esses pontos não são revertidos mesmo que o pedido seja contestado depois.
    • Qualquer visitante, mesmo sem login, pode acessar a página de boas práticas e o diretório de instituições parceiras.

## 6. Decisões registradas
Resumo de todas as decisões tomadas até agora, para referência rápida da equipe.
Aspecto	Decisão registrada
Sistema de pontos	Valor fixo por doação concluída; só acumulam; permanecem mesmo que o pedido “Entregue” seja contestado depois (sem reversão, por enquanto). Tela dedicada “Meus Pontos”. Sem efeito sobre prioridade de pedidos ou trocas — é só indicador de reputação.
Telefone de contato	Continua visível como texto nas telas de detalhe, além do botão/link direto para WhatsApp e do chat interno.
Endereço	Oculto por padrão nas telas de detalhe. Só aparece se o doador permitir explicitamente ao cadastrar ou editar o material (opção por anúncio, não é configuração global da conta).
Logística de coleta/entrega	Combinada livremente entre doador e receptor (chat ou WhatsApp); não entra tela de agendamento no MVP.
Formulário de cadastro de material	Nome, Tipo (lista fixa de categorias — seção 7.4), Descrição, Quantidade em estoque, Imagem. Substitui os campos “Modelo”/“Sobre” do protótipo original.
Itens doados	Modelo de estoque com quantidade por anúncio.
Favoritar → Pedido	Confirmado: são duas ações separadas. O pedido nunca é criado automaticamente ao favoritar; “Fazer Pedido” é sempre um passo manual.
Perfis de doador	Qualquer tipo de perfil pode doar. A interface mostra apenas o nome de quem doou, sem rótulo fixo.
Cadastro de usuário	CPF obrigatório. Telefone obrigatório. Endereço completo passa a ser opcional. “Escola” opcional.
Administrador	Conta criada manualmente no banco de dados (flag simples). Sem fluxo de convite ou autopromoção no MVP.
Terminologia	“Interesse” é renomeado para “Favorito” em toda a interface.
Conteúdo educativo e instituições	Página fixa + diretório cadastrado manualmente por administrador; acessível sem login.
Painel administrativo	Entra no MVP: moderação de itens, gestão de instituições parceiras e usuários denunciados.

## 7. Requisitos funcionais (revisados)
7.1 Autenticação e cadastro
    • Login por e-mail ou CPF + senha.
    • Cadastro com usuário, e-mail, senha, nome completo, telefone (obrigatório) e CPF (obrigatório).
    • Estado, cidade, endereço, bairro, CEP e “Escola” são opcionais.
7.2 Exploração e busca
    • Busca textual por nome da peça.
    • Grade de itens com imagem, nome, descrição curta, nome de quem doou e ação de favoritar.
    • Modal de detalhes com tipo, descrição, estoque e contato do doador (telefone sempre; endereço condicional).
7.3 Favoritos e pedidos
    • Favoritar item e poder remover o favorito depois.
    • Aba “Favoritos” no perfil, listando os itens marcados.
    • “Fazer Pedido” é sempre uma ação manual e separada de favoritar, nunca automática.
    • Listar pedidos feitos, com status (Pendente, Entregue, Cancelado).
7.4 Gestão de doações (lado do doador)
    • Formulário de cadastro/edição de peça com os campos: Nome, Tipo, Descrição, Quantidade em estoque, Imagem.
    • Campo “Tipo” é um seletor com categorias pré-definidas (lista fixa para o MVP):

• Computadores	• Fogão
• Tablets	• Micro-ondas
• Monitores	• Rádios
• Teclados	• Telefones
• Impressoras	• Celulares
• Câmeras Fotográficas	• Carregadores
• Aparelhos de Som	• Baterias
• Lâmpadas Eletrônicas	• Pilhas
• Televisores	• Fios
• Geladeira	

    • No cadastro/edição do item, o doador decide se permite exibir o endereço de retirada naquele anúncio específico (opção por item, não é uma configuração geral da conta).
    • CRUD completo: cadastrar, editar, excluir itens doados.
    • Visualizar e responder pedidos recebidos para cada item, alterando o status ou cancelando.
7.5 Sistema de reputação (pontos)
    • Ao marcar um pedido como “Entregue”, o doador recebe uma quantidade fixa de pontos.
    • Pontos são cumulativos e não são revertidos, mesmo que o pedido seja contestado depois (regra válida por enquanto).
    • Tela “Meus Pontos” exibe o saldo acumulado do usuário.
    • Pontos funcionam apenas como indicador de reputação — sem efeito sobre prioridade de pedidos ou trocas.
7.6 Comunicação
    • Chat interno 1:1 entre doador e interessado, vinculado a um pedido.
    • Telefone sempre exibido como texto nas telas de detalhe do pedido.
    • Link direto para WhatsApp (wa.me) como alternativa ao chat interno.
7.7 Conteúdo educativo e instituições parceiras
    • Página pública (sem necessidade de login) com boas práticas de cuidado e descarte de eletrônicos.
    • Diretório de instituições parceiras (nome, endereço, tipo de material aceito, contato), cadastradas manualmente por administradores.
7.8 Painel administrativo
    • Moderação de itens publicados (aprovar/remover).
    • Gestão de instituições parceiras (cadastrar, editar, remover).
    • Gestão de usuários denunciados (visualizar denúncias, suspender conta).
    • Acesso restrito a usuários com papel de administrador.

## 8. Requisitos não funcionais
    • LGPD: cadastro coleta CPF; endereço é opcional e sua exibição a terceiros é opt-in por anúncio — reduz exposição de dados pessoais por padrão.
    • Controle de acesso por papel: usuário comum × administrador.
    • Responsividade: confirmar se versão mobile é necessária já no MVP.
    • Performance: grades e listas devem paginar ou usar scroll incremental conforme a base cresce.
    • Segurança: autenticação via Laravel Sanctum; validação de CPF e dados de contato no backend.

## 9. Suposições assumidas e pontos ainda em aberto
Praticamente tudo foi confirmado. Restam só estes dois pontos pequenos:
    • O toggle “permitir exibir endereço neste anúncio” — assumimos que vem desligado (oculto) por padrão, e o doador ativa manualmente se quiser. A confirmar.
    • A lista de 19 categorias do campo “Tipo” é fixa para o MVP (hardcoded ou seed no banco). Permitir que o admin crie novas categorias pelo painel fica como item de pós-MVP (seção 10), a menos que você prefira incluir já no MVP.

## 10. Escopo pós-MVP
    • Blog com conteúdo educativo próprio e recomendações, expandindo a página fixa de boas práticas.
    • Sistema de avaliação de 1 a 5 estrelas por pedido entregue com sucesso, complementando os pontos de reputação.
    • Autocadastro de instituições parceiras (hoje restrito a administradores).
    • Uso dos pontos como “moeda” ou critério de prioridade em pedidos (hoje é só indicador).
    • Gestão das categorias do campo “Tipo” pelo painel administrativo (hoje é lista fixa).

## 11. Próximos passos
    • Confirmar o valor padrão do toggle de exibição de endereço.
    • Fazer o seed inicial das 19 categorias no banco de dados.
    • Atualizar o modelo de dados: tabela de pontos/reputação, tabela de instituições parceiras, papel de administrador, flag de visibilidade de endereço por item.
    • Reorganizar o backlog de sprints: Autenticação → Exploração → Favoritos/Pedidos → Doações → Pontos → Chat/WhatsApp → Conteúdo educativo/Instituições → Painel administrativo.