# 🗳️ Urna Eletrônica Escolar

Sistema desenvolvido por mim para um **projeto escolar do Ensino Fundamental**, com o objetivo de realizar **eleições simuladas** com os alunos. A urna é uma página web: os alunos votam como em uma eleição de verdade, digitando o número, conferindo o candidato na tela e confirmando.

Projeto feito em um único arquivo (`index.html`), sem dependências e sem servidor. Basta abrir no navegador.

## ✨ Funcionalidades

**Votação**
- Teclado numérico, com os botões BRANCO, CORRIGE e CONFIRMA
- Tela com nome, partido e foto do candidato (e vice, quando o cargo tem)
- Número inexistente vira voto nulo
- Aviso sonoro e tela de FIM ao terminar todos os cargos
- Suporte a teclado físico (números, Enter, Backspace)

**Área do administrador (protegida por senha)**
- Cadastro de cargos (número de dígitos, vagas, vice) e de candidatos (número, nome, partido, foto)
- Edição manual dos votos
- Zerésima, para zerar os votos antes de começar
- Boletim de Urna (BU) ao encerrar a votação
- Apuração animada, com votos embaralhados e somados em "seções", gráfico de barras e anúncio do eleito
- Regras de empate e de segundo turno
- Desfoque de fotos, para gravar vídeos sem expor os alunos
- **Backup dos dados:** botão para baixar um arquivo `urna-backup.json` com cargos, candidatos, fotos e votos, e para carregá-lo depois em outro computador
- Botão para restaurar os dados iniciais

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro
- `localStorage` para guardar os dados no navegador
- Web Audio API para os sons da urna

## ▶️ Como usar

1. Baixe ou clone o repositório
2. Abra o `index.html` no navegador
3. Para votar, use a tela principal
4. Para configurar, clique em **Área do administrador (professor)**

### 💾 Backup

Como os dados ficam salvos apenas no navegador do computador usado, a urna tem um sistema de backup:

1. Entre na **Área do administrador** e abra a aba **Resumo e votos**
2. Clique em **Baixar backup** para gerar o arquivo `urna-backup.json`
3. Em outro computador (ou depois de limpar o navegador), abra a urna, entre na área do administrador e clique em **Carregar backup**

> O backup contém fotos e votos dos alunos. Guarde o arquivo com cuidado e **não o publique no GitHub**.

Para trocar a senha e outros ajustes, edite as constantes no início do `<script>`:

```js
const TITULO          = "Eleição Escolar";
const SENHA           = "1234";   // senha do administrador
const VOTOS_POR_SECAO = 5;        // votos por "seção" na apuração
const SEGUNDO_TURNO   = true;     // segundo turno para cargo com vice
```

## 🎓 Objetivos educacionais

- Aproximar os alunos do processo eleitoral de forma prática
- Exercitar a cidadania: escolher, votar e respeitar o resultado
- Trabalhar matemática com contagem de votos e porcentagens
- Mostrar como a tecnologia pode apoiar o ensino com os recursos que a escola já tem

## 🏫 Na prática

O sistema foi criado para um projeto social e escolar do Ensino Fundamental e aplicado com os alunos da escola, com 4 cargos (Deputado Federal, Senador, Presidente e Vice-Presidente) e 55 eleitores. A cabine de votação foi feita com anteparo de papelão para preservar o sigilo.

> Os candidatos e dados de exemplo deste repositório são fictícios. Nenhuma informação real dos alunos foi publicada.

## ⚠️ Limitações

Esta é uma versão **educativa**. Os dados ficam apenas no navegador do computador usado, e a senha do administrador está no código. Não deve ser usada em eleições reais.

## 🚀 Próximos passos

- Definir a regra de desempate antes da votação
- Reforçar a segurança
- Aplicar a urna em outras turmas e votações da escola

## 📄 Licença

Distribuído sob a licença MIT.
