🗳️ Urna Eletrônica Escolar

Urna eletrônica em formato de página web, criada para uma eleição simulada em uma escola. Os alunos votam como em uma eleição de verdade: digitam o número, conferem o candidato na tela e confirmam.

Projeto feito em um único arquivo (index.html), sem dependências e sem servidor. Basta abrir no navegador.

✨ Funcionalidades

Votação

Teclado numérico, com os botões BRANCO, CORRIGE e CONFIRMA
Tela com nome, partido e foto do candidato (e vice, quando o cargo tem)
Número inexistente vira voto nulo
Aviso sonoro e tela de FIM ao terminar todos os cargos
Suporte a teclado físico (números, Enter, Backspace)

Área do administrador (protegida por senha)

Cadastro de cargos (número de dígitos, vagas, vice) e de candidatos (número, nome, partido, foto)
Edição manual dos votos
Zerésima, para zerar os votos antes de começar
Boletim de Urna (BU) ao encerrar a votação
Apuração animada, com votos embaralhados e somados em "seções", gráfico de barras e anúncio do eleito
Regras de empate e de segundo turno
Desfoque de fotos, para gravar vídeos sem expor os alunos
Backup e restauração dos dados em arquivo .json
🛠️ Tecnologias
HTML, CSS e JavaScript puro
localStorage para guardar os dados no navegador
Web Audio API para os sons da urna
▶️ Como usar
Baixe ou clone o repositório
Abra o index.html no navegador
Para votar, use a tela principal
Para configurar, clique em Área do administrador (professor)

Para trocar a senha e outros ajustes, edite as constantes no início do <script>:

js
const TITULO          = "Eleição Escolar";
const SENHA           = "1234";   // senha do administrador
const VOTOS_POR_SECAO = 5;        // votos por "seção" na apuração
const SEGUNDO_TURNO   = true;     // segundo turno para cargo com vice
🎓 Objetivos educacionais
Aproximar os alunos do processo eleitoral de forma prática
Exercitar a cidadania: escolher, votar e respeitar o resultado
Trabalhar matemática com contagem de votos e porcentagens
Mostrar como a tecnologia pode apoiar o ensino com os recursos que a escola já tem
🏫 Na prática

Aplicada em uma escola com 4 cargos (Deputado Federal, Senador, Presidente e Vice-Presidente) e 55 eleitores. A cabine de votação foi feita com anteparo de papelão para preservar o sigilo.

⚠️ Limitações

Esta é uma versão educativa. Os dados ficam apenas no navegador do computador usado, e a senha do administrador está no código. Não deve ser usada em eleições reais.

🚀 Próximos passos
Definir a regra de desempate antes da votação
Reforçar a segurança
Aplicar a urna em outras turmas e votações da escola
📄 Licença

Distribuído sob a licença MIT.
