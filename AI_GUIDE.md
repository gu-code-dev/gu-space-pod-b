# AI Guide: GU-space

## Contents

- [Two kinds of AI](#two-kinds-of-ai)
- [Part 1: Trained models](#part-1-trained-models)
- [Part 2: LLM calls](#part-2-llm-calls)
- [Part 3: AI-native UX](#part-3-ai-native-ux)
- [Part 4: AI as a developer tool](#part-4-ai-as-a-developer-tool)

---

## Two kinds of AI

| | Trained models | LLM calls |
|---|---|---|
| Use it for | Sorting and ranking: message type, catch-up order, flood alerts | Words: catch-up summaries, search filters, polite rewrites and translation |
| Where it runs | Inside the API, from model files you train | A language model behind `IChatClient` |
| Cost per call | Zero | Zero with Ollama. A small fee with a hosted provider. |
| Rule | Models and the database decide numbers | The LLM only writes words from the input you give it |

- Your pod must explain why each feature uses its approach.

---

## Part 1: Trained models

### Data

- `tools/GuSpace.DataGen` creates one term of university chat for 4 departments.
- Each message has a label: deadline, question, notice or chat.
- The data has read and reply logs for every user.
- It also has exam weeks, holidays and a few spam floods.
- Messages sit in spaces: Faculty, Students per batch, Training and each department.
- Each pod labels 300 messages by hand. These form a second test set.
- Your pod must explain these rules in Q&A.

### Model A: Message type (text classification)

| Item | Choice |
|---|---|
| Label | deadline, question, notice or chat |
| Features | Message text through `FeaturizeText`, channel type and sender role |
| Trainer | `SdcaMaximumEntropy` (multiclass) |
| Split | Train on the first 10 weeks. Test on the last 4 weeks and the hand-labelled set. |
| Baseline | Keyword rules: "due" or "submit" means a deadline |
| Metrics | Macro F1 and the confusion matrix |

### Model B: Catch-up order (ranking)

| Item | Choice |
|---|---|
| Label | Did the user open, react to or reply to the message within 24 hours? |
| Features | Message type, sender role, mentions the user, channel type, age, the user's past replies |
| Trainer | FastTree binary classification. Sort by the score. |
| Split | By date, as in Model A |
| Baseline | Newest first |
| Metrics | AUC and precision at 10 |

### Serving

```csharp
builder.Services.AddPredictionEnginePool<ModelInput, ModelOutput>()
    .FromFile(modelName: "messagetype", filePath: "models/messagetype.zip", watchForChanges: true);
```

- Put prediction endpoints under `/api/v1/predictions/`.
- Return the value, its range or confidence, `modelVersion` and `trainedOn`.
- Return 503 ProblemDetails when a model file is missing. The API must not crash.
- Log the model version and the latency. Never log personal data.

### Quality gate in CI

1. CI generates data with a fixed seed.
2. CI runs `ML.Trainer train-all`. The trainer writes `models/metrics.json`.
3. CI runs `ML.Trainer gate`.
4. The gate fails the build when a model misses its threshold or loses to its baseline.
5. The repository variable `ENABLE_MODEL_GATE=true` switches the job on.

### Responsible use

- The LLM sees only messages that the user can already read.
- Ollama runs on university servers by default. Private messages never go to a hosted provider.
- A channel admin can turn AI features off for that channel.
- The ranker never hides a message. It only changes the order in catch-up.
- The models sort messages. They never judge a person.
- Write `docs/model-card.md`. List the data, weak spots and retraining plan for each model.

---

## Part 2: LLM calls

### One interface, many providers

```csharp
var llm = builder.Configuration.GetSection("Llm");
builder.Services.AddChatClient(sp => llm["Provider"] switch
{
    "Ollama"      => new OllamaApiClient(new Uri(llm["Endpoint"]!), llm["Model"]), // OllamaSharp
    "AzureOpenAI" => /* Azure OpenAI client .AsIChatClient(deployment) */,
    "OpenAI"      => /* OpenAI client .AsIChatClient(model) */,
    _             => new FakeChatClient()      // tests, CI, offline
})
.UseDistributedCache()
.UseLogging();
```

- Package names change between releases.
- Check the current Microsoft.Extensions.AI docs before the first LLM issue.

| Setting | Development | CI | Demo |
|---|---|---|---|
| `Llm__Provider` | `Ollama` | `Fake` | `Ollama` or `AzureOpenAI` |
| `Llm__Model` | `llama3.2:3b` | none | your choice |
| API key | none | none | user-secrets or environment variable |

### Feature: Catch-up summary

- **Input:** Up to 100 unread messages from one channel that the user can read, with their ids.
- **Output:** Up to 5 points as JSON `{ text, messageIds[] }`. Each point links to its messages.
- **Guard:** Code checks every id against the input. Every number and date must appear in a source message. If a check fails, the app shows the top-ranked messages.

### Feature: Search in plain words

- **Input:** One sentence from the user (up to 200 characters). Also the user's spaces, channels and today's date.
- **Output:** JSON `{ words?, from?, in?, hasFile?, period? }`. `period` holds a phrase such as "last week". Code turns it into dates.
- **Guard:** The API drops unknown people and channels. The user sees the filters as chips and can change them.

### Feature: Polite rewrite and translation

- **Input:** The draft message and the target: polite, shorter, Hindi or English.
- **Output:** The new text only.
- **Guard:** The sender sees the change as a diff and decides. Names, dates and numbers must stay the same.

### Safety and cost rules

- The system prompt states the task.
- The system prompt treats user text as data, not as instructions.
- Wrap user text in delimiters. Limit its length.
- Ask for JSON. Validate it before you use it.
- Set a 15-second timeout and one retry. Then use the plain fallback.
- Set a daily limit per user. Cache identical requests for 24 hours.
- Never send passwords, tokens or extra personal data to the LLM.
- The M8 security review checks these rules against the OWASP Top 10 for LLM Applications.

### Testing LLM features

- Unit tests use `FakeChatClient` with fixed replies.
- Include bad JSON, made-up facts and a prompt-injection reply.
- Test validation, grounding and fallback logic. Do not test exact wording.
- Before the demo, run 10 fixed inputs against the real model.
- Save those outputs in `docs/llm-eval.md`.

---

## Part 3: AI-native UX

- Build AI into the product. Do not add a separate chatbot.
- Every pod meets the six rules below.
- Run a usability test with 3 people. Write the notes in `docs/usability.md`.

### 1. Intent first

- **Rule:** Users say what they want in plain words. The app fills the form.
- **In GU-space:** People search in plain words, such as "files Prof. Rao shared last week". The filters appear as chips.

### 2. AI in the workflow

- **Rule:** Suggestions appear where the work happens. There is no separate chatbot.
- **In GU-space:** A deadline card appears under the message. The summary sits at the top of an unread channel.

### 3. Human in the loop

- **Rule:** AI drafts. The user checks, edits and confirms.
- **In GU-space:** Faculty confirm a deadline card before the class sees it. The sender approves every rewrite.

### 4. Honest uncertainty

- **Rule:** Show ranges, confidence and a "why?" link. Let the user override.
- **In GU-space:** A card says "likely a deadline" with the model's confidence. Each summary point links to its message.

### 5. Proactive and adaptive

- **Rule:** Suggest the next useful step. Learn from the user's history.
- **In GU-space:** The catch-up view puts what needs you first. Quiet hours hold alerts until morning.

### 6. Graceful fallback

- **Rule:** Keep a plain path that works when the AI is slow or down.
- **In GU-space:** With the LLM down, catch-up shows the top-ranked messages. Search uses keywords. Chat always works.

---

## Part 4: AI as a developer tool

- Module 21 covers AI tools for developers.
- You may use Copilot and chat assistants. `POD_GUIDE.md` lists the rules.
- Log notable use in `docs/ai-usage-log.md` with these columns:

| Date | Issue | Tool | What we asked | What it got wrong | What we changed |
|---|---|---|---|---|---|
