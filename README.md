<div align="center">

# 📊 Sistema de Avaliação de Desempenho  
### 🏢 TechSoluções — Sistema de Meritocracia

<img src="https://img.shields.io/badge/Status-Concluído-2532eb?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Projeto-Atividade%20Prática-449fe5?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Versão-1.0-000000?style=for-the-badge"/>

</div>

---

## 🎯 Sobre o Projeto

O **Sistema de Avaliação de Desempenho** é uma aplicação web desenvolvida para simular um modelo de **meritocracia corporativa**, onde colaboradores podem ser avaliados com base em:

✔️ Cargo  
✔️ Salário atual  
✔️ Quantidade de faltas  
✔️ Quantidade de atrasos  

O sistema calcula automaticamente:

- 📈 Percentual de reajuste
- 💰 Valor do aumento
- 🆕 Novo salário
- 🚫 Bloqueio de reajuste em caso de pendências

---

# 🖥️ Demonstração da Interface
<img width="959" height="377" alt="image" src="https://github.com/user-attachments/assets/5260c199-b5f4-4714-9039-6bc6ef35bfb5" />


## 📋 Formulário de Avaliação

- Inserção de nome
- Seleção de cargo
- Registro de salário
- Controle de faltas e atrasos

## 📊 Resultado Dinâmico

- Mensagem verde ✅ para reajuste aprovado
- Mensagem vermelha 🚨 para reajuste bloqueado
- Cálculo automático via JavaScript

---

# ⚙️ Regras de Negócio

| Cargo       | Percentual de Reajuste |
|------------|------------------------|
| 👨‍🎓 Aprendiz | 0% |
| 👨‍💼 Analista | 10% |
| 👨‍💼 Gerente  | 15% |
| 👨‍💼 Diretor  | 20% |

### ✅ Condição para Aprovação:
- 0 faltas
- 0 atrasos

Caso contrário:

🚫 Reajuste bloqueado  
📌 Orientação para procurar o RH  

---

# 🧠 Lógica do Sistema

```javascript
if (faltas === 0 && atrasos === 0) {
   // Reajuste aprovado
} else {
   // Reajuste bloqueado
}
✔️ Manipulação do DOM
✔️ Cálculos com porcentagem
✔️ Condicionais
✔️ Template Strings
✔️ Validação de dados
```

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="50"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="50"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="50"/>
</div>

HTML5 → Estrutura da página  
CSS3 → Estilização e layout  
JavaScript → Lógica de avaliação e cálculos  

## 📂 Estrutura do Projeto

```
📁 sistema-avaliacao
 └── index.html
```

Arquivo único contendo:

Estrutura HTML  
Estilização CSS interna  
Script JavaScript  

## ✨ Funcionalidades

✔️ Interface limpa e organizada  
✔️ Layout dividido em formulário + histórico  
✔️ Feedback visual com cores  
✔️ Cálculo automático de aumento  
✔️ Bloqueio inteligente por faltas/atrasos  

## 🎓 Objetivos da Atividade

Praticar manipulação de DOM  
Aplicar lógica condicional  
Trabalhar com eventos em JavaScript  
Criar interface funcional com HTML e CSS  
Simular regras reais de negócio  

## 🚀 Possíveis Melhorias Futuras

🔄 Histórico acumulativo de avaliações  
💾 Armazenamento em LocalStorage  
📊 Dashboard com gráfico de desempenho  
🔐 Sistema de login  
🎨 Versão responsiva aprimorada  

<div align="center">
💼 Sistema de Meritocracia — TechSoluções  
Desenvolvido para fins acadêmicos 📚
</div>
