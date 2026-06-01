# 📝 Anotações de Estudo: Semana 01

Use este documento para registrar seu progresso, principais aprendizados, resumos e trechos de código importantes estudados nesta semana.

> [!TIP]
> **Dica**: Para manter seu workspace limpo, duplique este arquivo e mude o nome para `semana-02.md`, `semana-03.md`, etc., à medida que avançar no cronograma!

---

## 📊 Progresso da Semana
- [ ] Segunda-feira: Arrow Functions, Destructuring e Modules
- [ ] Terça-feira: Métodos de Array e Manipulação de Dados
- [ ] Quarta-feira: Assincronismo no JavaScript (Promises e Async/Await)
- [ ] Quinta-feira: TypeScript Básicos (Tipos, Interfaces e Funções)
- [ ] Sexta-feira: TypeScript Avançado para Front-End

---

## 🧠 Aprendizados Principais

### [Tópico 1 da Semana]
*Escreva um breve resumo em suas palavras sobre o que você aprendeu.*

### [Tópico 2 da Semana]
*Escreva um breve resumo em suas palavras sobre o que você aprendeu.*

---

## 💻 Trechos de Código Úteis
*Guarde aqui trechos de código interessantes para consultas rápidas no futuro.*

```typescript
// Exemplo prático de tipagem de props em React com TypeScript
interface UserCardProps {
  name: string;
  age: number;
  email?: string; // Propriedade opcional
  isActive: boolean;
}

export function UserCard({ name, age, email, isActive }: UserCardProps) {
  return (
    <div className={`card ${isActive ? 'active' : 'inactive'}`}>
      <h3>{name}</h3>
      <p>Idade: {age}</p>
      {email && <p>Email: {email}</p>}
    </div>
  );
}
```

---

## ❓ Dúvidas e Desafios
- *O que foi mais difícil de entender esta semana?*
- *Que termos ou conceitos ainda precisam de mais pesquisa?*

---

## 🏆 Autoavaliação da Semana
- **Compreensão Geral**: ⭐ ⭐ ⭐ ⭐ ⭐ (1 a 5 estrelas)
- **Dedicação de Tempo**: (ex: Consegui cumprir as 2 horas diárias / Estudei menos que o planejado)
- **Próximos Passos**: *Qual o meu foco para começar bem a próxima semana?*
