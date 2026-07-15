# Sistema de Autenticação – Projeto de Testes de Software

## Sobre o Projeto

Projeto desenvolvido durante o FAP da Aponti com o objetivo de aplicar na prática as etapas do Software Testing Life Cycle (STLC) em um sistema de autenticação.

Atuei como **QA Lead da Equipe 3**, sendo responsável por apoiar o planejamento das atividades de teste, acompanhar a execução dos cenários definidos, organizar os artefatos produzidos pela equipe e garantir a correta utilização das práticas propostas para a atividade.

A experiência contribuiu para o desenvolvimento de competências relacionadas à qualidade de software, elaboração de casos de teste, rastreabilidade, documentação de defeitos, colaboração em equipe e utilização de ferramentas amplamente empregadas no mercado de QA.

---

## Objetivo do Projeto

Validar a conformidade de um sistema de autenticação com seus requisitos funcionais, não funcionais e regras de negócio, garantindo a qualidade do produto por meio da elaboração, execução e documentação de testes de software.

---

## Escopo dos Testes

Foram avaliadas as seguintes funcionalidades:

* Login com usuário e senha;
* Validação de credenciais;
* Mensagens de erro para dados inválidos;
* Bloqueio de usuário após múltiplas tentativas de falha;
* Controle de acesso a áreas restritas;
* Logout;
* Tempo de resposta;
* Proteção de dados sensíveis;
* Regras de segurança da autenticação.

---

## Metodologia Utilizada

O projeto seguiu as etapas do **Software Testing Life Cycle (STLC)**:

1. Análise dos requisitos;
2. Planejamento dos testes;
3. Criação dos casos de teste;
4. Execução dos testes;
5. Registro de evidências;
6. Reporte e gerenciamento de defeitos;
7. Encerramento e análise dos resultados.

---

## Ferramentas Utilizadas

* GitHub
* GitHub Issues
* GitHub Projects (Kanban)
* GitHub Codespaces
* Live Server
* Microsoft Excel
* Microsoft Word
* PDF

---

## Cobertura dos Testes

| Categoria               | Casos de Teste             |
| ----------------------- | -------------------------- |
| Autenticação            | CT-01, CT-02, CT-03        |
| Validação de Campos     | CT-04, CT-05, CT-06, CT-07 |
| Bloqueio de Usuário     | CT-08, CT-13, CT-14        |
| Controle de Acesso      | CT-09                      |
| Performance             | CT-10                      |
| Logout                  | CT-11                      |
| Interface e Usabilidade | CT-12                      |
| Segurança               | CT-15, CT-16               |

---

## Resultados Obtidos

### Métricas da Execução

| Indicador                 | Resultado |
| ------------------------- | --------- |
| Casos de Teste Planejados | 16        |
| Casos de Teste Executados | 16        |
| Testes Aprovados          | 12        |
| Testes Reprovados         | 4         |
| Taxa de Sucesso           | 75%       |
| Taxa de Falha             | 25%       |
| Bugs Identificados        | 3         |

### Principais Validações

✅ Login com credenciais válidas

✅ Validação de campos obrigatórios

✅ Restrição de acesso a áreas administrativas

✅ Processo de logout

✅ Tempo de resposta inferior a 2 segundos

✅ Proteção contra exposição de dados sensíveis

✅ Sensibilidade a maiúsculas e minúsculas na senha

### Defeitos Encontrados

**BUG #01 – Bloqueio antecipado do usuário**

* Severidade: Média
* O sistema bloqueia o usuário na terceira tentativa incorreta, permitindo apenas duas tentativas efetivas de erro.

**BUG #02 – Contagem incorreta de tentativas**

* Severidade: Média
* A interface informa uma quantidade de tentativas diferente da especificada na regra de negócio.

**BUG #03 – Mensagem de erro inconsistente**

* Severidade: Baixa
* Ao informar senha incorreta para um usuário existente, o sistema exibe mensagem indicando usuário inexistente.

---

## Artefatos Produzidos

* Planilha de Casos de Teste
* Evidências de Execução
* Relatório de Bugs
* Relatório de Encerramento dos Testes
* Registro das atividades no GitHub Projects

---

## Conclusão

O sistema apresentou bom desempenho em requisitos relacionados à segurança, autenticação, controle de acesso e proteção de dados sensíveis. Entretanto, foram identificadas inconsistências relacionadas à regra de negócio de bloqueio por tentativas inválidas e à comunicação de erros ao usuário.

Os resultados obtidos permitiram exercitar práticas fundamentais de Quality Assurance, incluindo planejamento, execução, documentação de testes, rastreamento de defeitos e análise de métricas de qualidade.
