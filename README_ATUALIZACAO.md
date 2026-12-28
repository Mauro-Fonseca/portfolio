# Portfólio Mauro Júnior — atualização 28/12/2026

A versão anterior é um site estático (HTML, CSS e JavaScript). Mantive essa arquitetura, as cores, a tipografia, a foto, o desenho do ConectaFree e os endereços existentes. Não é necessário instalar React, Vite ou qualquer dependência para executar ou publicar este projeto.

## Arquivos

| Caminho | Operação | Alteração |
|---|---|---|
| `index.html` | Substituir | Apresentação sênior, projetos, ConectaFree publicado, resumo profissional, currículo e navegação |
| `about.html` | Substituir | Experiência MJS e PSV, Smartengo Inventory, Power BI e competências |
| `styles/style.css` | Substituir | Preserva os estilos originais e acrescenta estilos dos novos elementos e ajustes responsivos |
| `index-en.html` | Criar | Página inicial em inglês |
| `about-en.html` | Criar | Página sobre em inglês |
| `scripts/main.js` | Criar | Menu mobile compartilhado, atributos de acessibilidade e ano no rodapé |
| `assets/cv/Curriculo_Mauro_Junior_PT.pdf` | Criar | Currículo geral em português |
| `assets/cv/Resume_Mauro_Junior_EN.pdf` | Criar | Currículo geral em inglês |

Os arquivos originais de imagens em `assets/` foram preservados byte a byte. O seletor PT/EN utiliza páginas HTML separadas, sem depender de JavaScript. Os links internos usam caminhos relativos e o endereço anterior `#conectafree` continua disponível.

## Como aplicar

1. Crie uma branch ou backup do repositório atual.
2. Extraia este ZIP em uma pasta temporária. Copie para a raiz do seu repositório os arquivos indicados acima, preservando a estrutura das subpastas. Não substitua a pasta `.git`.
3. Abra o `index.html` no navegador. Opcionalmente, na raiz do projeto, rode `py -m http.server 8000` e acesse `http://localhost:8000/`. Não há etapa de build.
4. Confira as quatro páginas, os botões PT/EN, a navegação em telas pequenas, o menu mobile, os links externos e o download dos dois currículos.
5. Revise os textos e confirme se tem autorização para exibir publicamente os nomes dos projetos/clientes e os contatos. O projeto de IA foi apresentado de forma genérica, sem o nome interno Radar SmartMix, dados reais, código ou capturas industriais; está identificado como piloto não implantado em produção. O mockup de celular é ilustrativo, não uma captura atual do app. A descrição não informa que o ConectaFree é propriedade do desenvolvedor nem afirma que os pagamentos atuais ocorrem dentro do aplicativo.
6. Somente após aprovar o conteúdo, faça commit e push para a branch apropriada. Use um Preview Deployment no Vercel para revisão antes de integrar à branch de produção. O endereço atual poderá ser preservado.

## Validação

- As quatro páginas passaram pela conferência de estrutura HTML, atributos de idioma, referências locais, âncoras e caminhos dos PDFs (60 referências verificadas).
- O JavaScript passou na verificação de sintaxe e nos testes de lógica de abrir/fechar menu, Escape, fechar ao navegar, alteração do tamanho da janela e atualização do ano.
- Os dois PDFs foram renderizados e conferidos visualmente; ambos têm uma página.
- O teste de renderização em navegador não pôde ser executado nesta sessão: o executável Chromium estava ausente e o download de instalação retornou HTTP 403. A aparência em desktop e mobile, a execução real do menu e os downloads pelo navegador ainda precisam de conferência local. Os links externos foram preservados a partir do projeto (e-mail profissional adicionado); sua disponibilidade não foi validada durante os testes.
- Nenhum deploy, commit ou alteração no repositório/ambiente do usuário foi realizado.
