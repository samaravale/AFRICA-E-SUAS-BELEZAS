# África e suas Belezas

Portal turístico responsivo sobre belezas naturais, culturais e históricas da África.

## Estrutura

- `index.html` — página inicial
- `destinos/destino.html` — página dinâmica dos destinos
- `css/` — estilos principais e específicos
- `js/` — navegação, animações, galeria e dados dos destinos
- `imagens/` — fotografias locais utilizadas no projeto

## Executar localmente

Com Python instalado:

```powershell
cd "c:\Users\DESKTOP\Desktop\africa e suas belezas"
python -m http.server 5500
```

Acesse `http://localhost:5500`.

Também é possível abrir `index.html` diretamente, mas o servidor local é recomendado para melhor funcionamento dos links com parâmetros.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie todos os arquivos do projeto para a branch `main`:

```powershell
git init
git add .
git commit -m "Cria portal África e suas Belezas"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

3. No GitHub, abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha `main` e a pasta `/ (root)` e clique em **Save**.
6. Aguarde a publicação e use a URL fornecida pelo GitHub Pages.
