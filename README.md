### Hi, I'm Alaa Tarek 👋

**AI automation engineer.** I build LLM systems that survive production: agents with
real tools, RAG with evaluation suites, and services you can measure.

Python · LangChain · LangGraph · n8n · FastAPI · RAG & evals

Portfolio site: **https://latarq527-gif.github.io/portfolio/**

I freelance in AI automation (since mid-2025) and I am a 4th-year PharmD student. The
pharmacy background is why I care about citations, groundedness and refusing to
answer when the evidence is not there.

---

## What I've built

Four projects, each with working code, tests, CI, and numbers measured by running
them, not by estimating.

| Project | What it proves | Measured |
| --- | --- | --- |
| **[llmops-gateway](https://github.com/latarq527-gif/llmops-gateway)** | Production LLM service: per-request tracing, cost accounting, rate limiting, Prometheus metrics, Docker | 347 req/s cold and 446 req/s warm on 1 vCPU; p95 9.3 ms; live demo on Render |
| **[rag-eval-lab](https://github.com/latarq527-gif/rag-eval-lab)** | RAG with an evaluation suite and a CI quality gate, over 159 real documentation pages | recall@5 86.2% (hybrid), MRR 0.676, and a reported failure: 0% abstention |
| **[support-triage-agent](https://github.com/latarq527-gif/support-triage-agent)** | LangGraph agent with real tools, a hard human-approval boundary on refunds, and an eval suite | 90% action accuracy on 20 labelled tickets; unsafe refunds blocked by the graph, proven by tests |
| **[doc-pipeline](https://github.com/latarq527-gif/doc-pipeline)** | PDF → summary, flashcards and concept map, scored against the document itself | 88.5% summary coverage, 97.6% card coverage, 0 ungrounded cards |

Earlier: **[pdf-to-visuals](https://github.com/latarq527-gif/pdf-to-visuals)** — an
open-source browser tool that turns PDFs, Word and PowerPoint files into summaries,
mind maps and study material. No account, no key required, MIT licensed.

---

## How I work

- **Measure, then claim.** Every number in a README comes from a run whose raw report
  is committed next to it. If a metric is bad, it goes in the README with the plan to
  fix it.
- **Guardrails are code, not promises.** Money-moving actions stop at an approval
  node; the tool underneath refuses the amount too, and a test proves both.
- **Small, readable layers.** Config from the environment, one seam per external
  dependency, no secrets in the repository.

---

<div dir="rtl" align="right">

### علاء طارق

مهندس أتمتة بالذكاء الاصطناعي. أبني أنظمة LLM تشتغل فعلًا في الإنتاج: وكلاء بأدوات
حقيقية، RAG مع تقييم جودة، وخدمات قابلة للقياس.

Python · LangChain · LangGraph · n8n · FastAPI · RAG والتقييم

أعمل في أتمتة الذكاء الاصطناعي بشكل حر من منتصف ٢٠٢٥، وأنا طالب صيدلة في السنة
الرابعة. خلفيتي في الصيدلة هي سبب اهتمامي بالاقتباسات الدقيقة وبأن النظام يعرف يقول
«مش متأكد» بدل ما يخترع إجابة.

الموقع: **https://latarq527-gif.github.io/portfolio/**

**أربع مشاريع، كل واحد بكود شغال وتيستات وCI وأرقام مقاسة من تشغيل حقيقي:**

- **[llmops-gateway](https://github.com/latarq527-gif/llmops-gateway)** — خدمة LLM
  جاهزة للإنتاج: تتبع لكل طلب، حساب التكلفة، تحديد معدل الطلبات، مقاييس Prometheus،
  وDocker. القياس: 347 طلب/ثانية بذاكرة تخزين باردة، و446 ساخنة، على vCPU واحد.
- **[rag-eval-lab](https://github.com/latarq527-gif/rag-eval-lab)** — RAG مع مجموعة
  تقييم وبوابة جودة في CI على ١٥٩ صفحة توثيق حقيقية. القياس: recall@5 = 86.2%.
- **[support-triage-agent](https://github.com/latarq527-gif/support-triage-agent)** —
  وكيل LangGraph بأدوات حقيقية وحد صلب للموافقة البشرية قبل أي استرجاع مالي. القياس:
  دقة 90% على 20 تذكرة، والاسترجاعات الخطرة محجوبة بدليل من التيستات.
- **[doc-pipeline](https://github.com/latarq527-gif/doc-pipeline)** — ملف PDF إلى ملخص
  وبطاقات وخريطة معرفة، بتقييم مقابل المستند نفسه. القياس: تغطية الملخص 88.5%،
  وتغطية البطاقات 97.6%، وصفر بطاقات غير مستندة للنص.

**طريقتي في الشغل:** كل رقم في أي README جاي من تشغيل فعلي وتقريره الخام مرفوع معاه.
لو مؤشر وحش، بيتكتب في الـREADME مع خطة إصلاحه، مش بيتخبّى.

مفتوح لفرص هندسة الذكاء الاصطناعي عن بُعد.

</div>
