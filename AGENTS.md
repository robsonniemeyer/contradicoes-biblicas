# Diretrizes Metodológicas e Editoriais (`AGENTS.md`)

Este documento define o método, os critérios de rigor factual e filológico, o tom editorial e os padrões de formatação para a manutenção e expansão do arquivo `README.md`. Qualquer colaborador humano ou agente de IA deve seguir estritamente estas diretrizes para garantir que o projeto permaneça metodologicamente irrepreensível, verificável e reprodutível.

---

## 1. Princípio Epistemológico e Tom Editorial

* **Postura Estoica e Racional:** A linguagem deve ser formal, sóbria, serena e analítica. O objetivo é expor evidências textuais com honestidade intelectual, jamais atacar crenças ou adotar tom sarcástico, militante ou ofensivo.
* **Premissa Central:** O documento parte da análise lógica e filológica interna do texto. As contradições são apresentadas como evidências naturais de autoria, transmissão e edição humanas, sem necessidade de adjetivações emocionais.
* **Neutralidade Factual:** Deixe os versículos e suas raízes originais falarem por si mesmos. O texto explicativo deve ser conciso, preciso e estritamente fiel ao que está escrito nos manuscritos de referência.

---

## 2. Critérios de Inclusão e Rigor Filológico

Para que uma nova ocorrência seja adicionada ao `README.md`, ela **deve** atender simultaneamente a todos os critérios abaixo:

* **Incompatibilidade Direta:** Deve haver uma contradição clara e verificável — seja numérica, cronológica, geográfica, narrativa ou lógica — entre duas ou mais passagens.
* **Evitar Ambiguidades Poéticas:** Não incluir passagens cuja divergência dependa exclusivamente de metáforas óbvias, hipérboles literárias ou interpretações forçadas fora de contexto.
* **Referência Primária Exata:** Toda afirmação deve conter a referência bíblica completa (Livro, capítulo e versículo(s)).
* **Primazia da Fonte Original (Regra Inegociável):** Toda citação deve apresentar **sempre** o texto em sua melhor fonte original **antes** da tradução em português:
  * **Antigo Testamento:** Hebraico (Texto Massorético — *Biblia Hebraica Stuttgartensia*), acompanhado de transliteração padronizada.
  * **Novo Testamento:** Grego Koiné (Texto Crítico — *Nestle-Aland*), acompanhado de transliteração padronizada.
* **Análise Semântica e de Tradução Obrigatória:** Cada entrada deve conter um item dedicado à análise semântica, explicando o peso lexical, gramatical ou de crítica textual dos termos originais, bem como eventuais tentativas de harmonização em traduções modernas (como ARC, ARA, NVI ou Septuaginta).

---

## 3. Categorização Obrigatória

Toda nova entrada deve ser classificada em uma das três seções existentes:

1. **Contradições Numéricas e Históricas:** Divergências de datas, idades, quantidades, preços, genealogias factuais ou atribuição de feitos históricos.
2. **Contradições Narrativas:** Relatos conflitantes sobre a sequência, o local, os participantes ou o desfecho de um mesmo evento.
3. **Contradições Lógicas e Teológicas:** Afirmações mutuamente excludentes sobre atributos divinos, leis morais, condições de salvação ou princípios doutrinários.

---

## 4. Padrões de Formatação e Usabilidade (Mobile-First)

A experiência de leitura em telas pequenas (smartphones) é prioridade absoluta.

* **Proibição de Tabelas:** Nunca utilizar tabelas em Markdown (`|---|`), pois quebram a leitura horizontal em dispositivos móveis.
* **Hierarquia Clara:**
  * Usar `##` para as grandes categorias.
  * Usar `###` para o título de cada ocorrência (preferencialmente em forma de pergunta direta ou descrição concisa).
  * Usar listas com marcadores (`*`) para contrapor as passagens e apresentar a análise semântica.
* **Ênfase Visual:** Destacar em **negrito** a referência bíblica no início de cada item da lista, os termos-chave conflitantes e o rótulo **Análise semântica e de tradução:**.
* **Ordem de Citação dos Originais:** Logo após a referência bíblica, inserir o texto original em itálico, seguido de sua transliteração entre parênteses, um travessão (`—`) e, por fim, a tradução/descrição em português: `*original* (*transliteração*) — Tradução`.

### Modelo Padrão de Entrada

```markdown
### Título conciso da ocorrência
* **Livro A X:Y:** *texto original* (*transliteração*) — Descrição direta destacando o **elemento conflitante A**.
* **Livro B W:Z:** *texto original* (*transliteração*) — Descrição direta destacando o **elemento conflitante B**.
* **Análise semântica e de tradução:** Explicação concisa sobre o significado lexical, a sintaxe original ou a variante manuscrita que sustenta a divergência.
```

---

## 5. Protocolo de Verificação e Reprodutibilidade

Antes de finalizar qualquer edição no `README.md`, o agente ou editor deve executar o seguinte checklist:

1. **Verificação Cruzada:** Conferir cada capítulo e versículo citado diretamente nos textos originais (Massorético/Nestle-Aland) e nas traduções de referência (ARC/ARA).
2. **Ordem e Precisão Filológica:** Confirmar que a fonte original (hebraico ou grego) precede a tradução em todas as entradas, validando grafia, sinais massoréticos/acentuação grega e transliteração.
3. **Teste de Redundância:** Garantir que a ocorrência já não esteja listada sob outro título.
4. **Auditoria de Tom:** Reler as adições para assegurar ausência de ironia, juízo de valor ou linguagem informal.
5. **Checagem Mobile:** Confirmar que não há tabelas, blocos de texto excessivamente longos (parágrafos com mais de 5 linhas) ou quebras de hierarquia Markdown.