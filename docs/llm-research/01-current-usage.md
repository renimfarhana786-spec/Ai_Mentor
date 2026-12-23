

Current AI Usage & Architecture Audit (01-current-usage.md)


1. Repo & Code Baseline

• Repo root: /workspaces/Ai_Mentor/Ai_Mentor
• Branch: research/lightweight-llm-from-2c
• Commit: 2c539ccc2654af4c7b6b008bc59cd0f4e5474d1f
• Python environment: GitHub Actions CI runs on Python 3.11 (.github/workflows/ci.yml:286), while my current Codespace is running Python 3.14.2 (/home/codespace/.python/current/bin/python3). Transformers 5.x requires Python 3.11+ (tested on Python 3.11+ and PyTorch 2.6+), so there isn't an obvious version conflict on paper, though I'm treating Python 3.11 as my reference baseline to stay aligned with CI.

2. Files Inspected & How They Were Checked


File(s)	Inspection Status
config.py, manager.py, base.py, gemini_provider.py, groq_provider.py, validation.py, assistant_service.py, lesson_pipeline.py, schemas, requirements.txt
	Read from pasted content
lessons.py, jobs.py, syllabus.py, code.py, summary.py, assistant.py
	Read from sed output
quiz.py, flashcards.py
	Checked via grep, not fully printed
backend/routes/aiRoutes.js, backend/services/assistantAIService.js
	Partially inspected (relevant timeout sections only)
embedding_provider.py
	Identified via grep; not read in full (out of initial prototype scope)
backendAdmin/controllers/summaryController.js, backendAdmin/controllers/syllabusController.js
	grep only (fetch(, AbortSignal, AI_SERVICE_URL); returned no matches, though broader admin AI integration remains partially unchecked



3. API Endpoints & How Workflows Run


Workflow	Endpoint File	Endpoint Function	What It Calls
Lesson generation
	ai_service/backend/api/v1/endpoints/lessons.py	POST /generate → generate_lesson()	Queues run_tracked_lesson(data, base_filename) as a background task
Lesson job status
	api/v1/endpoints/jobs.py	GET /status/{job_id}	get_job_status(job_id)
Transcript
	api/v1/endpoints/jobs.py	GET /transcript/{filename}	get_transcript_content(...)
Syllabus
	api/v1/endpoints/syllabus.py:9,20	generate_syllabus()	provider_manager.generate_syllabus(data)
Code explanation
	api/v1/endpoints/code.py:9-10	explain_code()	provider_manager.explain_code(data)
Summary
	api/v1/endpoints/summary.py:10-12	generate_summary()	provider_manager.generate_summary(data)
Quiz
	api/v1/endpoints/quiz.py	quiz endpoint	provider_manager.generate_quiz(data)
Flashcards
	api/v1/endpoints/flashcards.py	flashcards endpoint	provider_manager.generate_flashcards(data)
Assistant chat
	api/v1/endpoints/assistant.py:15-16	assistant_chat()	assistant_service.generate_assistant_response(data)


4. Provider Routing, Line Numbers & Implementation Details


ai_service/backend/services/providers/manager.py

• generate_lesson_script: line 47
• generate_syllabus: line 73
• generate_quiz: line 98
• generate_flashcards: line 190
• generate_summary: line 253
• explain_code: line 311

ai_service/backend/services/providers/base.py

• generate_lesson_script: line 140
• generate_syllabus: line 169
• generate_quiz: line 204
• generate_flashcards: line 253
• explain_code: line 290
(Note: There is no generate_summary method in BaseAIProvider.)

Key Routing Findings

• Provider-class path: generate_lesson_script, generate_syllabus, and explain_code in manager.py call gemini_provider.* and groq_provider.*, which inherit the template methods from BaseAIProvider. These three workflows already follow the provider-class pattern, so they are the most natural candidates for a future local provider, subject to approved routing and testing.
• Direct manager helper path: Even though generate_quiz() and generate_flashcards() exist in base.py, the endpoints route through provider_manager.generate_quiz and provider_manager.generate_flashcards. Meanwhile, summary has no provider-class method in base.py at all and is implemented only in manager.py. Inside manager.py, quizzes, flashcards, and summaries run their own logic and call generate_gemini_content() and generate_groq_content() directly. These three workflows would require explicit routing or refactoring in manager.py during an approved integration phase; adding a provider class alone is not sufficient.
• Assistant path: assistant_service.py:64 (generate_assistant_response(data)) calls generate_gemini_chat_content() directly with no Groq fallback.
• Embeddings: Uses a separate embedding_provider.py path and is out of scope for my initial text-generation prototype.

Provider Implementation Details

• Gemini (GeminiProvider.provider_name = "gemini"): Uses GEMINI_MODEL for general tasks and GEMINI_EXPLAIN_MODEL for code analysis. Intentionally ignores max_tokens in _generate_raw_completion, per the code comment.
• Groq (GroqProvider.provider_name = "groq"): Uses GROQ_MODEL for general tasks and GROQ_EXPLAIN_MODEL for code analysis. Defaults to temperature=0.7 and max_tokens=2000, unless overridden per call.

5. Failure & Fallback Behavior


Workflow	Fallback & Retry Logic	Final Failure Behavior
Lesson script
	Gemini → Groq	Raises ProviderGenerationError
Syllabus
	Gemini → Groq	Returns HTTP 503
Code explanation
	Gemini → Groq	Returns HTTP 502 (detail="Both AI providers failed to analyze the code.")
Quiz
	Up to 2 outer attempts; within each attempt, tries Gemini first, then falls back to Groq	Silently returns {"questions": []} if both attempts fail
Flashcards
	Up to 2 outer attempts; within each attempt, tries Gemini first, then falls back to Groq	Returns HTTP 503 if both attempts fail
Summary
	Up to 2 outer attempts; within each attempt, tries Gemini first, then falls back to Groq	Returns HTTP 503 if both attempts fail
Assistant
	Gemini only	Returns a safe error dict (no Groq fallback)

6. Repo Config & Default Models (ai_service/backend/config.py)


Env Variable	Repository Default	Notes
GEMINI_API_KEY
	None (Required)	validate_config() raises an error if missing
GEMINI_MODEL
	gemini-2.5-flash	Overridable via get_model_config()
GEMINI_EXPLAIN_MODEL
	gemini-3.8-flash	Copied from repo config; not yet verified against currently published Gemini model names
GROQ_API_KEY
	None (Optional)	Enables Groq fallback when set
GROQ_MODEL
	llama-3.3-70b-versatile	Overridable via get_model_config()
GROQ_EXPLAIN_MODEL
	openai/gpt-oss-120b	Overridable via get_model_config()
GROQ_ENABLED
	bool(GROQ_API_KEY)	Derived automatically
LLM_TIMEOUT_SECONDS
	60	Default Python LLM timeout
MAX_ACTIVE_LESSON_JOBS
	2	Concurrency cap in lessons.py


7. Timeout Deadlines Across Layers


Layer	File / Setting	Timeout Value
Python LLM
	config.py (LLM_TIMEOUT_SECONDS)	60 s
Gemini client
	gemini_provider.py	Converts 60 s to 60000 ms for HttpOptions
Groq client
	groq_provider.py	60 s
Assistant Node service
	backend/services/assistantAIService.js:5 (TIMEOUT_MS)	20000 ms (20 s)
Text chunking route
	backend/routes/aiRoutes.js	20000 ms (20 s)
Code explanation route
	backend/routes/aiRoutes.js (/explain-code)	60000 ms (60 s)


8. Validation Rules & Gaps Spotted

1. Lesson script length: The prompt in base.py asks for 45–60 words in a classroom tone. In validation.py, validate_lesson_script() requires a string, collapses whitespace, rejects empty text, and rejects text longer than 10,000 characters—but it does not check the 45–60 word count.
2. Summary concept count: The prompt requests 5–8 key concepts, but SummaryResponse only checks for at least one non-empty concept.
3. Syllabus structure: The prompt requests exactly 3 modules with 2 video lessons each, but there is no Pydantic model enforcing those counts.
4. Code explanation schema: base.py explicitly requires six keys in the response: summary, explanation, issues, suggested_code, time_complexity, and space_complexity.
5. Quiz failure contract: Unlike flashcards and summaries (which return HTTP 503), repeated quiz failures silently return {"questions": []} instead of surfacing an error.

9. Dependencies & Codespace Environment Status

• Declared vs. Used vs. Installed: ai_service/backend/requirements.txt pins torch==2.15.0, transformers==5.22.2, and langchain==1.5.0. However, git grep -n "import torch\|from torch\|import transformers\|from transformers\|import langchain\|from langchain" -- ai_service returned zero matches—none of the current Gemini/Groq code imports them. Furthermore, they are not installed in this Codespace (ModuleNotFoundError: No module named 'torch' and ModuleNotFoundError: No module named 'transformers'), and I have not performed or recorded a dependency-resolution test in this environment.
• Codespace Hardware:
	• CPU: 2 cores
	• RAM & Swap: 7.8 GiB total RAM (~4.8 GiB available at check time), 0 B swap
	• Disk: 32 GB total, 18 GB available
	• GPU & Local Servers: nvidia-smi: command not found and ollama: command not found. No NVIDIA GPU tooling is exposed in this Codespace, and the registered environment is CPU-only.
• Practical Takeaway: Architectural feasibility is supported by the code, while practical local inference is still untested on this machine. This Codespace works well for Phase 1 code analysis, Phase 2 model research, and Phase 3 dataset work, and it might handle very small CPU-only experiments later (if measured carefully against our 4.8 GiB free RAM and zero swap). GPU fine-tuning is not possible here, and no local inference runtime or model weights are currently installed.

10. Data Not Available (Unmeasured Metrics)

Because I only inspected the codebase and environment without running production traffic or benchmarks, I do not have data for:
• Production request volume
• Token usage per workflow
• Billing and API cost breakdowns
• Real p50/p95 response latency
• Gemini-to-Groq fallback frequency
• generation_cache hit rates
• Deployed production environment variable overrides

11. Preliminary Migration Ranking (Easiest to Hardest)

1. Lesson script (Easiest): Uses the provider-class path, and the async pipeline already logs provider/model metadata.
2. Syllabus: Uses the provider-class path, though its output structure needs tighter validation.
3. Summary: Simple JSON generation task, but implemented only in manager.py via direct helper calls.
4. Flashcards: Structured JSON with count and uniqueness checks, but uses the direct helper path in manager.py.
5. Quiz: Uses the direct helper path in manager.py and has an empty-result failure contract ({"questions": []}).
6. Code explanation: Uses the provider-class path, but requires heavier reasoning and produces larger outputs across six required fields.
7. Assistant: Gemini-only, conversational, and constrained by a tight 20-second Node timeout in assistantAIService.js.
8. Embeddings (Out of Scope): Uses a separate embedding_provider.py path and is excluded from the initial text-generation prototype.
