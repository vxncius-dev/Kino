# Política de Privacidade — Kino

**Última atualização:** 2026

Esta Política de Privacidade explica como o aplicativo **Kino** para Android lida com dados, permissões do sistema e comunicações externas, em conformidade com a legislação aplicável, incluindo a Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018).

---

## 1. Coleta zero em servidores próprios

- O Kino **não possui servidores próprios de rastreamento**, não utiliza SDKs de publicidade e não coleta, vende ou compartilha dados pessoais do usuário.
- Todas as preferências de uso (qualidade padrão, filtros de feed, preferências do player, histórico local de recomendações, vídeos salvos em Downloads e configurações de notificação) ficam armazenadas **exclusivamente no armazenamento interno do seu dispositivo**.

---

## 2. Autenticação opcional com conta Google

Você pode utilizar o Kino sem login (modo convidado ou modo anônimo). Caso opte por conectar uma ou mais contas Google:

- O fluxo de autenticação OAuth2 ocorre diretamente com os servidores oficiais do Google.
- O Kino **nunca tem acesso à sua senha** da conta Google.
- Os tokens de sessão são salvos apenas localmente no aparelho para sincronizar feed, inscrições, playlists, histórico e comentários.
- Você pode desconectar qualquer conta a qualquer momento pelo modal de contas no perfil.

---

## 3. Integrações externas opcionais

Quando ativadas pelo usuário nas configurações, certas funcionalidades realizam requisições diretas aos respectivos serviços:

- **YouTube / Google:** carregamento de feeds, buscas, vídeos, legendas, comentários e interações solicitadas por você.
- **SponsorBlock e DeArrow (opcionais):** consulta técnica apenas pelo identificador/prefixo hash do vídeo para segmentos puláveis e títulos/thumbnails alternativos.
- **Return YouTube Dislike (opcional):** consulta técnica apenas pelo identificador do vídeo para estimativa pública de dislikes.
- **Atualizações do aplicativo:** leitura periódica do arquivo público [`manifest.json`](https://raw.githubusercontent.com/vxncius-dev/Kino/main/manifest.json) hospedado no GitHub (e download opcional do APK via GitHub Releases), sem envio de identificadores pessoais.

---

## 4. Permissões do Android

Cada permissão utilizada pelo Kino possui finalidade clara e pode ser gerenciada na seção **Permissões** dentro da tela de perfil do app ou nas configurações do Android:

- **Internet e estado de rede:** reprodução de vídeos, adaptação automática de qualidade e envio de comentários.
- **Notificações (`POST_NOTIFICATIONS`) e Serviço em primeiro plano (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** exibição dos controles de mídia em segundo plano e alertas opcionais de novos vídeos de canais inscritos.
- **Microfone (`RECORD_AUDIO`, opcional):** utilizado exclusivamente quando você toca no microfone da busca por voz, processado pelo reconhecedor de fala do Android.
- **Instalar atualizações (`REQUEST_INSTALL_PACKAGES`, opcional):** utilizada somente quando você opta por baixar e instalar uma nova versão oficial do Kino a partir das Releases do GitHub.
- **Ignorar otimização de bateria (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, opcional):** oferecida apenas como opção manual para evitar que fabricantes com gerenciamento agressivo de bateria encerrem a reprodução em segundo plano ou atrasem notificações.

---

## 5. Downloads internos no aplicativo

Os vídeos baixados na seção **Downloads** ficam armazenados no diretório privado interno do Kino no seu dispositivo, sendo removidos integralmente caso você exclua o item, limpe os dados do aplicativo ou desinstale o Kino.

---

## 6. Retenção e exclusão de dados

Como nenhum dado pessoal é enviado a servidores do desenvolvedor, você possui controle total: desconecte sua conta no app, limpe os dados nas configurações do Android ou desinstale o Kino para apagar todos os registros locais imediatamente.

---

## 7. Segurança e contato

Todas as comunicações externas utilizam HTTPS. Para dúvidas sobre privacidade ou direitos previstos na LGPD, entre em contato pelo e-mail **[vxncius@gmail.com](mailto:vxncius@gmail.com)** ou acesse **[vxncius.com/kino/privacidade](https://vxncius.com/kino/privacidade)**.
