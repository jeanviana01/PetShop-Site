# 4 Patas · Banho e Tosa

Site estático do pet shop 4 Patas, com serviços, agendamento pelo WhatsApp e avaliações.

[Ver site](https://jeanviana01.github.io/PetShop-Site/)

Para testar no computador, rode `python -m http.server 8000` na raiz e abra http://localhost:8000/.

## Publicar avaliações

Com autorização do cliente, oculte os dados pessoais, envie a imagem para [assets/feedbacks/](assets/feedbacks/) e adicione o caminho à lista `items` em [assets/feedbacks.json](assets/feedbacks.json). O GitHub Pages publica a atualização pela branch `main`.

## Painel opcional com Supabase

O [painel](admin.html) começa desativado. Para configurá-lo:

1. Execute [supabase/setup.sql](supabase/setup.sql) no SQL Editor do projeto.
2. Crie o usuário responsável em **Authentication > Users** e adicione seu UUID à tabela `public.petshop_admins`.
3. Preencha `supabaseUrl` e `supabaseAnonKey` em [assets/config.js](assets/config.js) usando apenas a chave pública. Guarde senhas e chaves secretas fora do Git.
4. Após publicar, teste upload, leitura pública e exclusão com contas autorizadas e verifique o bloqueio para usuários comuns.
