# 📊 Projeto Calculadora de IMC (JavaFX)

## 📌 Sobre o Projeto

O **ProjetoCalculadoraIMC** é uma aplicação desktop desenvolvida em **Java** utilizando **JavaFX** para interface gráfica.

O sistema permite que o usuário insira seu **peso (kg)** e **altura (m)** e calcule automaticamente o **IMC (Índice de Massa Corporal)**.

Fórmula utilizada:

IMC = peso / (altura × altura)

O resultado é exibido na própria interface gráfica.

---

## 🖥️ Tecnologias Utilizadas

- Java (JDK 11 ou superior recomendado)
- JavaFX
- Programação Orientada a Objetos (POO)

---

## 📂 Estrutura do Projeto

Arquivo principal:

ProjetoCalculadoraIMC.java

Classe principal:

public class ProjetoCalculadoraIMC extends Application

---

## ⚙️ Funcionalidades

✔ Campo para inserir o peso  
✔ Campo para inserir a altura  
✔ Botão para calcular o IMC  
✔ Tratamento de erro para entradas inválidas  
✔ Interface centralizada e organizada  
✔ Suporte a vírgula ou ponto como separador decimal  

---

## 🧠 Lógica do Programa

1. O usuário digita o peso e a altura.
2. Ao clicar no botão "Calcular IMC":
   - Os valores são convertidos para double
   - O cálculo é realizado
   - O resultado é exibido com 2 casas decimais
3. Caso o usuário insira valores inválidos:
   - Uma mensagem de erro é exibida

Trecho principal da lógica:

double imc = peso / (altura * altura);
etiquetaResultado.setText(String.format("Seu IMC é: %.2f", imc));

Tratamento de erro:

catch (NumberFormatException ex) {
    etiquetaResultado.setText("Por favor, insira números válidos para peso e altura!");
}

---

## ▶️ Como Compilar

### 🔹 Sem configurar variável de ambiente do JavaFX:

javac --module-path CAMINHO_DO_JAVAFX/lib --add-modules javafx.controls ProjetoCalculadoraIMC.java

Substitua CAMINHO_DO_JAVAFX pelo caminho onde está a pasta do JavaFX no seu computador.

---

## ▶️ Como Executar

java --module-path CAMINHO_DO_JAVAFX/lib --add-modules javafx.controls ProjetoCalculadoraIMC

---

## 🖼️ Interface

A interface utiliza:

- VBox como layout principal
- Espaçamento de 10px
- Alinhamento central
- Padding de 10px
- Tamanho da janela: 300x250

---

## 📈 Possíveis Melhorias Futuras

- Exibir classificação do IMC (Abaixo do peso, Normal, Sobrepeso, etc.)
- Adicionar CSS para estilização
- Criar versão .jar executável
- Melhorar validação dos campos

---

## 📊 Classificação do IMC (Referência)

Menor que 18.5 → Abaixo do peso  
18.5 – 24.9 → Peso normal  
25 – 29.9 → Sobrepeso  
30 – 34.9 → Obesidade grau I  
35 – 39.9 → Obesidade grau II  
40 ou mais → Obesidade grau III  

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais em Java e JavaFX.

---

## 📄 Licença

Uso livre para aprendizado.