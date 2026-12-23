Current AI Usage & Architecture Audit (01-current-usage.md)
1. Repo & Code Baseline
Repo root: /workspaces/Ai_Mentor/Ai_Mentor
Branch: research/lightweight-llm-from-2c
Commit: 2c539ccc2654af4c7b6b008bc59cd0f4e5474d1f
Python environment: GitHub Actions CI runs on Python 3.11 (.github/workflows/ci.yml:286). My Codespace runs Python 3.14.2 (/home/codespace/.python/current/bin/python3). I am using Python 3.11 as my reference baseline to match CI. No installs or runtime tests have been run yet.
2. Files I Checked & How I Checked Them
File(s)How I Checked It
config.py, manager.py, base.py, gemini_provider.py, groq_provider.py, validation.py, assistant_service.py, lesson_pipeline.py, schemas, requirements.txt
Read from pasted file contents
lessons.py, jobs.py, syllabus.py, code.py, summary.py, assistant.py
Read from sed output
quiz.py, flashcards.py
Checked via grep, not printed in full
backend/routes/aiRoutes.js, backend/services/assistantAIService.js, backend/queues/videoQueue.js, backend/controllers/courseController.js, backend/routes/flashcardRoutes.js, backendAdmin/services/syllabusService.js, backendAdmin/services/summaryService.js
Checked only the relevant caller, validation, and timeout lines
embedding_provider.py
Found via grep; not read in full (skipping for the first text-gen prototype)
backendAdmin/controllers/summaryController.js, backendAdmin/controllers/syllabusController.js
Ran grep for fetch(, AbortSignal, and AI_SERVICE_URL and got no matches; haven't checked the rest of admin yet
3. API Endpoints, Callers & How Workflows Run
Syllabus response mismatch note: The Python prompt example (base.py:169) shows a single module object ({"title":"Module 1...", "lessons": [...]}), while Node validation (backendAdmin/services/syllabusService.js:32) and test_syllabus_generation.py require {"modules": [...]}. FastAPI (ai_service/backend/api/v1/endpoints/syllabus.py:9) does no wrapping and returns the LLM JSON directly. If a model follows the prompt example literally, Node will reject it. Needs verification against real Gemini/Groq responses.
Python AI Service Endpoints
WorkflowEndpoint FileEndpoint FunctionWhat It Calls
Lesson generation
ai_service/backend/api/v1/endpoints/lessons.pyPOST /generate → generate_lesson()Queues run_tracked_lesson(data, base_filename) as a background task
Lesson job status
api/v1/endpoints/jobs.pyGET /status/{job_id}get_job_status(job_id)
Transcript
api/v1/endpoints/jobs.pyGET /transcript/{filename}get_transcript_content(...)
Syllabus
api/v1/endpoints/syllabus.py:9,20generate_syllabus()provider_manager.generate_syllabus(data) (returns LLM JSON directly, no wrapper)
Code explanation
api/v1/endpoints/code.py:9-10explain_code()provider_manager.explain_code(data)
Summary
api/v1/endpoints/summary.py:10-12generate_summary()provider_manager.generate_summary(data)
Quiz
api/v1/endpoints/quiz.py:9generate_quiz()provider_manager.generate_quiz(data)
Flashcards
api/v1/endpoints/flashcards.py:9generate_flashcards()provider_manager.generate_flashcards(data)
Assistant chat
ai_service/backend/api/v1/endpoints/assistant.py:15-16assistant_chat()assistant_service.generate_assistant_response(data)
Python AI Service Endpoints
Learner & Admin Backend Callers
CallerFile & LineRoute CalledTimeout / Notes
Learner backend
backend/queues/videoQueue.js:22POST /generate (lesson)No explicit request timeout set
Learner backend
backend/controllers/courseController.js:654POST /generate-syllabusCalls Python syllabus route
Learner backend
backend/routes/flashcardRoutes.js:84POST /generate-flashcardsCalls Python flashcards route
Admin backend
backendAdmin/services/syllabusService.js:129POST /generate-syllabus15s timeout
Admin backend
backendAdmin/services/summaryService.js:86POST /generate-summary30s timeout
Learner & Admin Backend Callers
4. Provider Routing, Line Numbers & Implementation Details
ai_service/backend/services/providers/manager.py
generate_lesson_script: line 47
generate_syllabus: line 73
generate_quiz: line 98
generate_flashcards: line 190
generate_summary: line 253
explain_code: line 311
ai_service/backend/services/providers/base.py
generate_lesson_script: line 140
generate_syllabus: line 169
generate_quiz: line 204
generate_flashcards: line 253
explain_code: line 290
There is no generate_summary method in BaseAIProvider.
Routing Findings
Provider-class path: generate_lesson_script, generate_syllabus, and explain_code in manager.py call gemini_provider.* and groq_provider.*, which inherit the template methods from BaseAIProvider. Because these three already use the provider-class pattern, they are the most natural fit for a local provider later on, once we approve the routing and tests.
Direct manager helper path: Even though generate_quiz() and generate_flashcards() exist in base.py, the endpoints call provider_manager.generate_quiz and provider_manager.generate_flashcards. Meanwhile, summary has no method in base.py at all and lives only in manager.py. Inside manager.py, quizzes, flashcards, and summaries run their own logic and call generate_gemini_content() and generate_groq_content() directly. Adding a new provider class alone will not move these three over—they will need explicit routing or refactoring in manager.py if we decide to integrate them.
Assistant path: assistant_service.py:64 (generate_assistant_response(data)) calls generate_gemini_chat_content() directly with no Groq fallback.
Embeddings: Uses embedding_provider.py on a separate path, which I am leaving out of my initial text-generation prototype.
Provider Details
Gemini (GeminiProvider.provider_name = "gemini"): Uses GEMINI_MODEL for general tasks and GEMINI_EXPLAIN_MODEL for code explanation. Intentionally ignores max_tokens inside _generate_raw_completion, as noted in the code comments.
Groq (GroqProvider.provider_name = "groq"): Uses GROQ_MODEL for general tasks and GROQ_EXPLAIN_MODEL for code explanation. Defaults to temperature=0.7 and max_tokens=2000 unless overridden per call.
5. Failure & Fallback Behavior
WorkflowFallback & Retry LogicWhat Happens on Final Failure
Lesson script
Gemini → GroqRaises ProviderGenerationError
Syllabus
Gemini → GroqReturns HTTP 503
Code explanation
Gemini → GroqReturns HTTP 502 (detail="Both AI providers failed to analyze the code.")
Quiz
Up to 2 outer attempts; each attempt tries Gemini first, then GroqReturns {"questions": []} silently if both attempts fail
Flashcards
Up to 2 outer attempts; each attempt tries Gemini first, then GroqReturns HTTP 503 if both attempts fail
Summary
Up to 2 outer attempts; each attempt tries Gemini first, then GroqReturns HTTP 503 if both attempts fail
Assistant
Gemini onlyReturns a safe error dict (no Groq fallback)
6. Repo Config & Default Models (ai_service/backend/config.py)
Env VariableRepo DefaultNotes
GEMINI_API_KEY
None (Required)validate_config() raises an error if missing
GEMINI_MODEL
gemini-2.5-flashCan be overridden via get_model_config()
GEMINI_EXPLAIN_MODEL
gemini-3.8-flashCopied from repo config; I haven't checked if this is a current published Gemini model name
GROQ_API_KEY
None (Optional)Turns on Groq fallback when set
GROQ_MODEL
llama-3.3-70b-versatileCan be overridden via get_model_config()
GROQ_EXPLAIN_MODEL
openai/gpt-oss-120bCan be overridden via get_model_config()
GROQ_ENABLED
bool(GROQ_API_KEY)Derived automatically
LLM_TIMEOUT_SECONDS
60Default Python LLM timeout
MAX_ACTIVE_LESSON_JOBS
2Concurrency cap in lessons.py
7. Timeout Deadlines & Queue Retries Across Layers
LayerFile / SettingTimeout Value
Python LLM
config.py (LLM_TIMEOUT_SECONDS)60 s
Gemini client
gemini_provider.pyConverts 60 s to 60000 ms for HttpOptions
Groq client
groq_provider.py60 s
Learner video queue
backend/queues/videoQueue.js:22 (/generate)No explicit timeout set
Assistant Node service
backend/services/assistantAIService.js:5 (TIMEOUT_MS)20000 ms (20 s)
Text chunking route
backend/routes/aiRoutes.js20000 ms (20 s)
Code explanation route
backend/routes/aiRoutes.js (/explain-code)60000 ms (60 s)
Admin syllabus service
backendAdmin/services/syllabusService.js:129 (/generate-syllabus)15000 ms (15 s)
Admin summary service
backendAdmin/services/summaryService.js:86 (/generate-summary)30000 ms (30 s)
8. Validation Rules & Gaps I Found
Lesson script length: The prompt in base.py:140 asks for 45–60 words in a classroom tone. In validation.py, validate_lesson_script() checks for a string, collapses whitespace, rejects empty text, and rejects anything over 10,000 characters, but it never checks the 45–60 word count.
Summary concept count (MAX_ mismatch): The prompt asks for 5–8 key concepts, but Python (SummaryResponse) allows >= 1 non-empty concept, while Node allows 1–20 concepts. Neither side enforces the 5–8 range from the prompt.
Syllabus structure (MAX_ mismatch): The prompt (base.py:169) asks for 3 modules with 2 video lessons each (and shows a single module object in its example), while Python has no Pydantic model enforcing module or lesson counts. Meanwhile, Node (backendAdmin/services/syllabusService.js:32) validates a payload.modules array allowing 1–12 modules, 1–20 lessons per module, <= 120 total lessons, title length <= 120, duration <= 40, and unique titles.
Code explanation schema: base.py:290 requires six keys in the response: summary, explanation, issues, suggested_code, time_complexity, and space_complexity.
Quiz failure behavior: Unlike flashcards and summaries (which return HTTP 503), repeated quiz failures silently return {"questions": []} instead of throwing an error.
9. Dependencies & Codespace Status
Declared vs. Used vs. Installed: ai_service/backend/requirements.txt pins torch==2.15.0, transformers==5.22.2, and langchain==1.5.0. However, running git grep -n "import torch\|from torch\|import transformers\|from transformers\|import langchain\|from langchain" -- ai_service returned zero matches—none of the current Gemini or Groq code imports them. They also aren't installed in this Codespace (ModuleNotFoundError: No module named 'torch' and ModuleNotFoundError: No module named 'transformers'), and I haven't run or logged a pip dependency check here yet.
Codespace Hardware:
CPU: 2 cores
RAM & Swap: 7.8 GiB total RAM (~4.8 GiB available when I checked), 0 B swap
Disk: 32 GB total, 18 GB available
GPU & Local Servers: nvidia-smi: command not found and ollama: command not found. No NVIDIA GPU tooling is exposed in this Codespace, and the registered environment is CPU-only.
What this means: The code structure supports plugging in a local provider, but actual local inference hasn't been tested on this machine yet. This Codespace works fine for Phase 1 code review, Phase 2 model research, and Phase 3 dataset prep, and it might handle tiny CPU-only experiments later if I watch the 4.8 GiB free RAM limit carefully. GPU fine-tuning won't work here, and no local inference server or model weights are installed right now.
10. Data Not Available (Unmeasured Metrics)
Since I only read the code and checked the container without running live traffic or benchmarks, I don't have numbers for:
Production request volume
Token usage per workflow
Billing and API cost data
Real p50/p95 response latency
Gemini-to-Groq fallback frequency
generation_cache hit rates
Deployed production env-var overrides
11. Preliminary Migration Ranking (Easiest to Hardest)
Lesson script (Easiest): Uses the provider-class path, and the async pipeline already logs provider and model metadata.
Syllabus: Uses the provider-class path, though the output structure needs tighter validation and response-shape alignment (and the admin caller currently has a tight 15s timeout).
Summary: Simple JSON task, but lives only in manager.py via direct helper calls (and the admin caller has a 30s timeout).
Flashcards: Structured JSON with count and uniqueness checks, but uses the direct helper path in manager.py.
Quiz: Uses the direct helper path in manager.py and returns {"questions": []} when it fails.
Code explanation: Uses the provider-class path, but needs stronger reasoning and outputs larger responses across six required fields.
Assistant: Gemini-only, conversational, and capped by a 20-second Node timeout in assistantAIService.js.
Embeddings (Out of Scope): Uses embedding_provider.py on a separate path, so I'm skipping it for the first text-generation prototype.