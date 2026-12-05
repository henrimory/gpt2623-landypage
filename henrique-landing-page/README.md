# Henrique DEV — Landing Page

Landing page responsiva para apresentar a formação em Inteligências Artificiais Generativas Aplicadas à Programação – ChatGPT, concluída no SENAI Ary Torres.

## Como executar
1. Extraia o arquivo ZIP.
2. Abra `index.html` em um navegador moderno.

Não há backend, dependências ou processo de build. O projeto utiliza HTML5, CSS3 e JavaScript puro. A fonte externa é carregada do Google Fonts; caso esteja sem internet, o navegador usa fontes alternativas.

## Personalização da foto
No `index.html`, procure pelo comentário `Para usar sua foto` dentro da seção HERO. Substitua o bloco `.photo-placeholder` por:

```html
<img src="minha-foto.jpg" alt="Henrique Oliveira" style="width:100%;height:100%;object-fit:cover">
```

Coloque a imagem na mesma pasta do `index.html` e ajuste o nome do arquivo, se necessário.
