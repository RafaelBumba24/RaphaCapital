# Site institucional RAPHA CAPITAL

## O que está nesta pasta
| Ficheiro | Para que serve |
|---|---|
| `index.html` | O site público, com os dois formulários |
| `privacidade.html`, `termos.html`, `cookies.html`, `reembolsos.html`, `riscos.html` | Páginas legais (geradas por `mklegal.py`, que não é preciso publicar) |
| `admin.html` | Painel privado para consultar e tratar candidaturas |
| `js/config.js` | Onde se liga o site à base de dados **e onde se preenchem os dados da empresa** |
| `supabase/schema.sql` | Cria a base de dados e as regras de segurança |
| `supabase/functions/notificar/` | Aviso por e-mail de cada candidatura nova |

Enquanto `js/config.js` estiver vazio, o site funciona em **pré-visualização**: os formulários validam,
mas **não guardam nem enviam nada**, e o painel mostra três exemplos inventados.

## 1. Criar a base de dados (cerca de 10 minutos)
1. Crie uma conta e um projecto em https://supabase.com (há um plano gratuito).
2. Abra **SQL Editor**, cole todo o conteúdo de `supabase/schema.sql` e carregue em **Run**.
3. Em **Authentication > Users > Add user**, crie o seu utilizador com uma palavra-passe forte.
4. Em **Authentication > Sign In / Providers**, desligue o registo de novos utilizadores (*Allow new users to sign up*).
5. No **SQL Editor**, torne-se administrador (troque o e-mail se usou outro):

       insert into public.administradores (user_id)
       select id from auth.users where email = 'rafasuport2002@gmail.com';

## 2. Ligar o site e preencher os dados da empresa
Em **Project Settings > API**, copie o *Project URL* e a chave pública (*anon* ou *publishable*) para `js/config.js`.
**Nunca** coloque no site a chave *service_role* / *secret*.

No mesmo ficheiro, preencha o bloco `EMPRESA`: denominação social, NIF, registo comercial, sede, região do servidor
Supabase (escolha uma ao criar o projecto), n.º de registo/autorização na Agência de Protecção de Dados e a
autorização CMC/BNA (ou a indicação de que a actividade não a exige). Enquanto algo estiver por preencher, o site
mostra **"A preencher"** a amarelo no rodapé e nas políticas. **Não abra o site ao público com isso visível.**

Se já tinha executado uma versão anterior de `schema.sql`, veja o bloco de migração comentado no fim do ficheiro.

## 3. Publicar
Carregue a pasta inteira num alojamento de sites estáticos, por exemplo Netlify (arrastar a pasta),
Cloudflare Pages, Vercel ou o seu próprio servidor com HTTPS. Pode depois ligar um domínio próprio.
O painel fica em `https://o-seu-dominio/admin.html`.

## 4. Aviso de novas candidaturas por e-mail
1. Crie uma conta em https://resend.com e uma chave de API.
2. No Supabase, em **Edge Functions**, crie a função `notificar` com o código de `supabase/functions/notificar/index.ts`,
   e desligue nela a opção *Verify JWT* (a função confere o seu próprio segredo).
3. Nos segredos da função defina `RESEND_API_KEY`, `WEBHOOK_SECRET` (uma frase longa inventada por si),
   `AVISAR_EMAIL` e `PAINEL_URL`.
4. Em **Database > Webhooks**, crie um webhook na tabela `candidaturas`, evento **Insert**, que chama a função,
   com o cabeçalho `x-webhook-secret` igual ao `WEBHOOK_SECRET`.

Sem domínio verificado no Resend, o remetente de teste só envia para o e-mail com que abriu a conta.
Mesmo sem este passo, o painel mostra quantas candidaturas estão por tratar e actualiza-se a cada minuto.

## 5. Antes de abrir ao público
- [ ] Enviar uma candidatura de teste, vê-la no painel (com a prova de consentimento) e apagá-la.
- [ ] Preencher **todos** os dados da empresa em `js/config.js` (nenhum "A preencher" visível).
- [ ] Confirmar a notificação/autorização do tratamento junto da Agência de Protecção de Dados (Lei n.º 22/11), incluindo a
      transferência de dados para fora de Angola, **antes** de recolher dados reais.
- [ ] Confirmar com um jurista se as actividades dos programas exigem autorização da CMC ou do BNA (Lei n.º 14/21 e legislação do mercado de valores).
- [ ] Ter um jurista a rever as políticas e os termos antes da publicação.
- [ ] Confirmar o direito de usar cada imagem (fotografias, desenho do avião, pessoas, mapa). Guarde as licenças ou as provas de origem.
- [ ] Se acrescentar Google Analytics, Meta Pixel, vídeos ou mapas incorporados: é preciso um aviso de cookies com consentimento prévio e
      actualizar a política de cookies **antes** de os activar.
- [ ] Mudou a política de privacidade? Altere a data em `mklegal.py` (e corra-o) e `POLICY_VERSION` em `js/site.js`.
- [ ] Ligar o domínio com HTTPS e, no `index.html`, usar endereços absolutos em `og:image` quando o domínio existir.

## Alterar conteúdos
Os textos estão em `index.html`; as cores e tamanhos em `css/site.css`; os campos dos formulários em `js/site.js`
(se acrescentar um campo, acrescente-o também à tabela em `schema.sql` e à política de privacidade: só recolha o que for necessário).
Os textos legais estão em `mklegal.py`; depois de os mudar, corra `python3 mklegal.py` para regenerar as páginas.
