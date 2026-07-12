# 🦀 Miniguia de Estudos Ativos: Dominando a Linguagem Rust com NotebookLM

## 📌 Contexto e Objetivos
Este repositório foi desenvolvido como o entregável do desafio prático da plataforma DIO. O objetivo é registrar minha jornada de aprendizado ativo na linguagem **Rust**, utilizando o NotebookLM do Google como um copiloto para digerir conteúdos densos e consolidar a base teórica e prática da linguagem.

* **Tema Escolhido:** Fundamentos do Rust: Gerenciamento de Memória Seguro (sem Garbage Collector).
* **Objetivo de Estudo:** Compreender como o Rust garante segurança de memória em tempo de compilação e dominar as regras fundamentais de Ownership e Borrowing.

---

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM com dados oficiais e evitar "alucinações" da inteligência artificial, fiz o upload das seguintes fontes de alta qualidade:

1.  **The Rust Programming Language (O "Livro" de Rust)** - Capítulos sobre Ownership, References e Structs.
2.  **Rust by Example** - Exemplos práticos oficiais da comunidade sobre tipagem e concorrência.
3.  **Artigo Técnico: "Memory Safety in Rust"** - Um overview sobre como o compilador (rustc) trabalha por debaixo dos panos.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Documentação das iterações com o NotebookLM para extrair o melhor conhecimento, superando respostas genéricas.

### ❌ Prompt 1: Abordagem Superficial (Tentativa Frustrada)
* **O que perguntei:** "O que é Ownership em Rust?"
* **Resultado da IA:** A resposta foi muito parecida com uma busca comum do Google, citando regras de forma abstrata sem mostrar código prático.
* **Aprendizado:** Para conceitos complexos de Rust, a IA precisa de restrições de código e cenários de erro do mundo real.

### ✅ Prompt 2: Abordagem Avançada (Sucesso)
* **O que perguntei:** > *"Atue como um Engenheiro de Software Sênior especialista em Rust. Com base nas fontes fornecidas, explique o conceito de Ownership e Borrowing através de uma analogia com o mundo real. Em seguida, forneça um exemplo em código de um erro comum de compilação gerado pelo 'Borrow Checker' e explique detalhadamente como corrigi-lo."*
* **Resultado da IA:** Excepcional. A IA usou a analogia de "emprestar um livro" e trouxe um exemplo de código que causava o erro `move occurs due to value move`, resolvendo o problema logo em seguida com o uso de referências (`&`).

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumo Estruturado do Assunto: O Coração do Rust
Rust se destaca por ser uma linguagem de sistemas focada em três pilares: **segurança, velocidade e concorrência**. Ao contrário de Java ou Go, ela não usa um *Garbage Collector* rodando em tempo de execução para limpar a memória. Ao contrário de C++, ela não deixa a limpeza na mão do programador (o que evita vazamentos de memória).

O segredo do Rust é o **Borrow Checker**, um componente do compilador que checa em tempo de compilação se você está seguindo as regras de segurança. Se houver qualquer risco de vazamento de memória ou concorrência insegura (*data race*), o código simplesmente não compila.

### 2. 📝 Glossário de Conceitos-Chave
* **Ownership (Propriedade):** Cada valor em Rust tem um dono (uma variável). Só pode haver um dono por vez. Quando o dono sai de escopo, a memória é liberada automaticamente.
* **Borrowing (Empréstimo):** É a ação de criar referências para um valor sem pegar a posse dele. Pode ser imutável (`&T`) ou mutável (`&mut T`).
* **Regra de Ouro das Referências:** Você pode ter infinitas referências imutáveis para um dado ao mesmo tempo, OU apenas uma única referência mutável. Nunca ambas juntas.
* **Lifetimes (Tempo de Vida):** Parâmetros que indicam ao compilador por quanto tempo uma referência deve ser válida, garantindo que você não aponte para dados que já sumiram da memória.

### 3. 🔄 Prompts Reutilizáveis para Minhas Próximas Revisões
Copie e cole estes prompts no NotebookLM para continuar seus estudos de Rust:
```text
- "Com base no material enviado, crie 3 desafios de código pequenos com erros intencionais de 'Borrow Checker' para eu tentar resolver de cabeça."
- "Explique a diferença prática em Rust entre String e &str usando exemplos claros do gerenciamento de memória em Stack vs Heap."
- "Gere um resumo em formato de 'Cheat Sheet' (guia rápido de consulta) com a sintaxe de Pattern Matching e Enums em Rust."
