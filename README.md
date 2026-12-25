<img src="telas/capa.jpg" alt="Assist no computador, no tablet e no celular" />

# Assist

**Meu dia inteiro num app só.** Tarefas, hábitos, treino, comida, água, sono, agenda, diário e estudo, com voz e IA para registrar sem preencher formulário.

Produto próprio, feito para a minha rotina. Nasceu como um controle de hábitos e virou o painel do dia.

![O Assist em uso](telas/uso.gif)

> Tudo o que aparece nas imagens é fictício: roda num modo de demonstração, com banco de mentira.

## O problema

Tarefa num app, hábito em outro, treino num terceiro e a agenda em mais um. Cada um pede atenção e nenhum conversa com o outro. O que mais cansa nem é fazer, é registrar e decidir por onde começar.

## O que ele faz

**Registrar falando**
- Um botão de microfone em toda tela. Dá para dizer "fiz 3 séries de supino com 40, tomei duas garrafas de água e preciso ligar para o contador amanhã".
- A IA separa a fala em ações (tarefa, hábito, água, peso, treino, diário), mostra o que entendeu e só grava depois da confirmação.

**Decidir o dia**
- "Esvazia a cabeça": uma ideia por linha vira tarefa com projeto, prioridade e prazo.
- A IA propõe 3 focos e explica o porquê de cada um. Quem decide sou eu.

**Cuidar do corpo**
- Fichas de treino, carga por série, descanso cronometrado, recordes e um mapa de quais músculos já descansaram.
- Foto do prato vira refeição com calorias e proteína, com os números da tabela brasileira TACO.
- Treinos do Apple Watch entram por um atalho do iPhone.

**Aprender um pouco por dia**
- Trilhas de inglês e de IA na prática: vídeo, exercício, fala corrigida e uma missão para fazer na vida real.
- O que foi errado volta em cartões, com intervalo que cresce a cada acerto.

**Manter o ritmo**
- XP, nível, sequência e missões. Leve, para dar vontade de continuar, sem virar mais uma obrigação.

## Telas

<table>
<tr>
<td width="50%"><img src="telas/habitos.jpg" alt="Hábitos" /><br><sub><b>Hábitos:</b> o mês inteiro numa matriz, um risco por dia</sub></td>
<td width="50%"><img src="telas/corpo.jpg" alt="Corpo" /><br><sub><b>Corpo:</b> abre no próximo treino e mostra quem já descansou</sub></td>
</tr>
<tr>
<td width="50%"><img src="telas/tarefas.jpg" alt="Tarefas" /><br><sub><b>Tarefas:</b> quadro ou lista, por projeto</sub></td>
<td width="50%"><img src="telas/prioridades.jpg" alt="Prioridades" /><br><sub><b>Triturador:</b> os 3 focos do dia, com o primeiro passo de cada um</sub></td>
</tr>
<tr>
<td width="50%"><img src="telas/dieta.jpg" alt="Comida e água" /><br><sub><b>Comida e água:</b> foto do prato e garrafas do dia</sub></td>
<td width="50%"><img src="telas/agenda.jpg" alt="Agenda" /><br><sub><b>Agenda:</b> ligada ao Google Agenda</sub></td>
</tr>
<tr>
<td width="50%"><img src="telas/aprender.jpg" alt="Aprender" /><br><sub><b>Aprender:</b> lições curtas e missões da vida real</sub></td>
<td width="50%"><img src="telas/jogo.jpg" alt="Jogo" /><br><sub><b>Jogo:</b> nível, missões e conquistas</sub></td>
</tr>
</table>

### No celular

Não é a tela do computador espremida. Cada tela tem arrumação própria nos três tamanhos: no celular a agenda abre no dia e o microfone fica no polegar.

<p align="center">
<img src="telas/celular-hoje.jpg" width="23%" alt="Hoje no celular" />
<img src="telas/celular-corpo.jpg" width="23%" alt="Treino no celular" />
<img src="telas/celular-dieta.jpg" width="23%" alt="Comida e água no celular" />
<img src="telas/celular-agenda.jpg" width="23%" alt="Agenda no celular" />
</p>

### Dois visuais, um botão

O mesmo app em **Futurista** (esmeralda, luz nos cantos, menu no alto) e **Natural** (grafite, verde claro, menu lateral).

<img src="telas/hoje-natural.jpg" alt="Tela Hoje no visual Natural" />

## Como é feito

| | |
|---|---|
| Tela | React, TypeScript, Vite, Tailwind, TanStack Query |
| Banco | Supabase (Postgres) com trava de acesso em todas as 50 tabelas |
| Servidor | Edge Functions no Supabase e funções na Vercel |
| IA | Modelos da OpenAI para texto, voz e imagem |
| Testes | Vitest |

**Decisões que valem a leitura**
- **A IA propõe, a pessoa confirma.** Voz e foto do prato passam por uma tela de conferência antes de gravar. Errar na leitura custa um toque, não um dado errado no histórico.
- **Número de comida vem de tabela, não de palpite.** A IA reconhece o alimento e a porção. As calorias saem da TACO e, quando o item não está lá, o app marca como estimado.
- **O dia vira à meia-noite de Brasília.** Parece óbvio, mas o servidor conta em outro fuso e às 21h já seria amanhã. Focos, XP e missões usam uma regra só, com teste para a virada.
- **Acesso conferido no banco.** A chave é checada pelo Postgres a cada pedido, não só escondida na tela.
- **Demonstração sem servidor.** Um banco falso responde no lugar do verdadeiro, o que permite testar e fotografar cada tela sem tocar em dado pessoal.

## Status

No ar, em evolução. O acesso é só meu, por isso não há link aberto.

> 🔒 Este repositório é a vitrine do produto. O código-fonte é privado.

<sub>Fotos e textos de exercícios: <a href="https://github.com/yuhonas/free-exercise-db">free-exercise-db</a> e <a href="https://github.com/gugeldev/exercicios-bd-ptbr">exercicios-bd-ptbr</a>.</sub>

---

Feito por [Caio Cruz](https://github.com/CaiioFe) · [iacaio.com.br](https://iacaio.com.br)
