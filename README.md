# Análise Estatística do Questionário IMI (TCC)

Este repositório contém os scripts de processamento de dados e validação estatística desenvolvidos para o Trabalho de Conclusão de Curso (TCC) sobre **Gamificação em Métodos Ágeis**.

O projeto foca na análise do **Inventário de Motivação Intrínseca (IMI)**, realizando o tratamento de dados brutos e verificando a consistência interna das respostas.

## 📂 Estrutura do Repositório

- `IMI_forms_analysis.ipynb`: Jupyter Notebook contendo todo o pipeline de dados.
- `forms.xlsx`: Base de dados bruta (exemplo/anonimizada).

## 🚀 Funcionalidades do Script

O notebook realiza as seguintes operações de forma automatizada:
1.  **Limpeza de Dados:** Remoção de colunas de metadados e padronização de cabeçalhos.
2.  **Mapeamento Likert:** Conversão das respostas textuais ("Concordo", "Discordo") para escala numérica (1-5).
3.  **Tratamento de Itens Invertidos:** Inversão automática da pontuação para perguntas com viés negativo (ex: "Acho monótono").
4.  **Validação Estatística:** Cálculo do coeficiente **Alfa de Cronbach** para validar a confiabilidade do instrumento.

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **Pandas** (Manipulação de DataFrames)
- **NumPy** (Cálculos matemáticos)

## 📊 Resultados

O script calcula o Alfa de Cronbach final, retornando um valor que atesta a consistência da pesquisa.
> Resultado obtido no estudo: **0.803** (Alta consistência).

## 📝 Autor

**Ana Beatriz Norberto**
Estudante de Engenharia de Software - UnB
