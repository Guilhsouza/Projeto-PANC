# Raiz — Guia de PANCs

Aplicação acadêmica em React + Vite para explorar Plantas Alimentícias Não Convencionais.

## Requisitos
- Node.js 18 ou superior
- npm

## Executar
1. Extraia o ZIP e abra a pasta no VS Code.
2. No terminal, execute `npm install`.
3. Execute `npm run dev`.
4. Acesse `http://localhost:5173`.

## Recursos
- Catálogo inicial com 8 plantas.
- Busca e filtros por categoria.
- Ficha detalhada com parte utilizada, características nutricionais, cultivo, onde encontrar e cuidados.
- Favoritos armazenados no navegador.
- Layout adaptável a celular e computador.

## Personalização
Os dados estão no array `plants`, em `src/main.jsx`. O visual fica em `src/style.css`.

## Observações
É um protótipo front-end sem banco de dados ou painel administrativo. As imagens são carregadas de serviços externos e precisam de internet. O conteúdo é educativo: fotografias não identificam espécies com segurança; consulte fontes técnicas e pessoas qualificadas antes de cultivar ou consumir qualquer planta. Taioba exige atenção especial devido à possibilidade de confusão com espécies tóxicas ou irritantes.

Referências para aprofundamento:
- Embrapa: https://www.embrapa.br/
- Embrapa Infoteca: https://www.infoteca.cnptia.embrapa.br/
