# LifeFlow
Sistema de Foco
LIFEFLOW — MMDinfotech | versão inicial
1. Instale XAMPP com PHP 8 no Windows.
2. Extraia a pasta LifeFlow em C:\xampp\htdocs\LifeFlow.
3. No XAMPP, abra Config > PHP (php.ini). Ative extension=pdo_sqlite removendo o ponto e vírgula inicial, se necessário.
4. Inicie/reinicie Apache. Abra http://localhost/LifeFlow/.
5. O banco data/lifeflow.sqlite será criado automaticamente. Não precisa iniciar MySQL.
6. Para backup, pare Apache e copie a pasta data. Para restaurar, substitua a pasta com Apache parado.
Uso pessoal local: não há login nem separação de usuários. Não exponha à internet ou rede não confiável. A pasta data tem .htaccess para bloquear acesso HTTP no Apache; confirme que o acesso direto retorna 403.
Módulos: calendário, agenda, tarefas, projetos, notas, hábitos (registros individuais por data), metas, lançamentos financeiros, Pomodoro, reprodução de áudio local, tema claro/escuro. Não há integração meteorológica, notificações externas, PWA ou relatórios avançados nesta versão.
Teste: sintaxe PHP e JS verificada; execução SQLite não verificada neste ambiente por ausência do driver.

VERSÃO 2.0 — substitui as instruções de acesso da versão inicial.
Faça backup da pasta data antes de atualizar. Copie os arquivos novos sobre os antigos sem apagar data/lifeflow.sqlite. No primeiro acesso, crie o administrador com nome, usuário e senha de pelo menos 8 caracteres. Os registros antigos serão atribuídos a esse administrador. Em Gerenciar usuários, cadastre contas comuns ou administradores. Cada conta tem seus próprios registros. A exclusão de uma conta elimina seus registros; não é possível excluir a própria conta. Não há cadastro público. Remova logo.png antigo se existir. Contato: (83) 99824-9861. Use HTTPS se disponibilizar na rede; não exponha diretamente à internet. Teste de execução SQLite e responsividade em aparelhos reais ainda pendente.

VERSÃO 3.0 — Aparência
Abra Aparência na barra superior, escolha uma das oito fotos ou Sem imagem e clique em Salvar aparência. A seleção é salva por usuário no banco existente. O tema claro/escuro continua salvo no navegador. As imagens são locais, não exigem internet. O fundo usa blur de 3px e os cartões usam blur de 14px. Para atualizar, preserve a pasta data e substitua os demais arquivos, incluindo a nova pasta wallpapers. Faça backup antes.
