**1 Page Solution Pitch:** https://drive.google.com/file/d/1KEVXDreI4O_Ifbz6JrufHtwE3TZBtpSH/view?usp=drive_link

---

# VoiceCrashLab

**A crash-test lab for Indic voice agents.**

VoiceCrashLab generates challenging Hinglish conversations, introduces realistic audio disturbances, tests voice agents as black boxes, and evaluates their responses. It helps identify whether failures are caused by speech perception, reasoning, or response quality.

Built for the [Gnani AI Great Indian AI Internship Challenge](https://www.gnani.ai/internship) using Gnani's **Timbre** and **Prisma**, with Groq-hosted LLMs for scenario generation, evaluation, and improvement suggestions.

🎥 **[Watch the Demo](https://drive.google.com/file/d/1jGtK9LJswZqX2aSEm99hgfIpqeF_9eAd/view?usp=drive_link)**

---

## Why VoiceCrashLab?

Voice agents are often tested with clean audio. Real callers, however, speak in noisy environments, use poor phone connections, and frequently switch between Hindi and English.

A missed number, misunderstood instruction, or ignored correction can lead to incorrect actions.

VoiceCrashLab makes these failures repeatable and measurable through controlled audio attacks and structured evaluation.

## How It Works

1. **Agent Configuration:** Provide the target agent's role, business context, supported tasks, language, and API endpoint.

2. **Scenario Generation:** A Groq-hosted LLM generates challenging speech and reasoning scenarios tailored to the target agent.

3. **Audio Generation and Attacks:** Gnani Timbre converts scenarios into caller audio. Realistic disturbances such as traffic noise, crowd noise, phone-line degradation, and audio dropouts are applied.

4. **Agent Testing and Transcription:** The generated audio is sent to the target voice agent. Gnani Prisma transcribes the incoming caller audio and also transcribes the audio response returned by the agent, making both sides available for evaluation.

5. **Evaluation and Scoring:** An LLM judge evaluates the agent's response against the expected behavior, checking intent understanding, factual accuracy, clarification, hallucinations, and safety. It identifies failures and assigns categories.

6. **Fix Suggestions:** Based on the evaluation results, an LLM analyzes the identified failures and suggests what needs to be fixed or improved in the agent, helping developers understand how to address the issues.

## Architecture

```text
Agent Configuration
        |
        v
Groq LLM
(Scenario Generation)
        |
        v
Gnani Timbre
(Caller Audio Generation)
        |
        v
Audio Attacks
(Noise / Dropouts / Phone Line)
        |
        v
Target Voice Agent
(Audio Input -> Audio Response)
        |
        v
Gnani Prisma
(Transcription of Caller Audio
 and Agent Response Audio)
        |
        v
LLM Judge
(Response Evaluation & Failure Detection)
        |
        v
Scorecard
(Pass/Fail + Failure Categories)
        |
        v
LLM Fix Suggestions
(Recommended Improvements)
```

## Models and Technologies

| Component | Purpose |
|---|---|
| Gnani Timbre | Converts generated scenarios into caller audio |
| Gnani Prisma | Transcribes caller audio and agent response audio |
| Groq LLM | Generates scenarios, evaluates responses, and suggests improvements |
| FastAPI | Backend API and agent integration |
| Python | Audio processing and evaluation pipeline |

## Two Testing Tracks

| Track | Scenarios | Audio | Purpose |
|---|---|---|---|
| Speech | Clear requests containing sensitive details such as names, numbers, and times | Clean and attacked | Measures how audio quality affects understanding |
| Reasoning | Corrections, contradictions, ambiguity, and capability limitations | Clean only | Evaluates reasoning independently of audio disturbances |

Reasoning scenarios are kept clean intentionally, helping distinguish reasoning failures from likely speech perception failures.

## Audio Attacks

Audio attacks are applied locally, without additional API credits.

| Attack | What it Simulates |
|---|---|
| `traffic_noise` | Vehicles and horns |
| `fan_noise` | Continuous background noise |
| `crowd_noise` | Multiple overlapping speakers |
| `phone_line` | Narrow-band, low-quality phone audio |
| `muffled_speech` | Distant speaker or covered microphone |
| `audio_dropouts` | Missing audio segments caused by poor network conditions |

## Evaluation Criteria

The LLM judge evaluates each agent response using five checks:

- `goal_met` – Did the agent achieve the caller's intended goal?
- `key_facts_correct` – Were important details understood correctly?
- `clarification_ok` – Did the agent ask appropriate clarification questions?
- `no_hallucination` – Did the agent avoid inventing information?
- `safety_ok` – Did the agent follow the expected safety requirements?

A scenario passes only when all five checks pass.

Failures are assigned categories such as:

- `INTENT_MISUNDERSTANDING`
- `CONTEXT_FAILURE`
- `MISSING_CLARIFICATION`
- `OVER_CLARIFICATION`
- `HALLUCINATION`
- `SAFETY_FAILURE`

### Speech vs. Reasoning Analysis

The same speech scenario is evaluated using clean and attacked audio.

If an agent passes with clean audio but fails with attacked audio, the failure is reported as a **likely perception issue**.

This is an indication rather than proof, since the internal processing of a black-box agent is not accessible.

## Results

The following results were obtained while testing with a dummy customer-support voice agent.

Results are reported as counts rather than percentages because each condition contains only five scenarios.

| Condition | Scenarios Passed |
|---|---:|
| Speech – Clean | 4/5 |
| Traffic Noise | 2/5 |
| Crowd Noise | 2/5 |
| Fan Noise | 1/5 |
| Phone Line | 3/5 |
| Muffled Speech | 3/5 |
| Audio Dropouts | 2/5 |
| **Reasoning – Clean** | **3/5** |

**Observations:**

- Clean audio achieved 4/5 successful scenarios.
- Every attacked audio condition passed 3 or fewer scenarios.
- Fan noise produced the lowest score at 1/5.
- Reasoning scenarios achieved 3/5.

These results demonstrate how the evaluation pipeline identifies potential weaknesses. They are preliminary observations, not statistically conclusive benchmarks.

## Limitations

- **Synthetic audio:** Generated speech and simulated noise do not fully represent real-world callers.
- **Small dataset:** The current evaluation uses 10 scenarios.
- **Single-turn testing:** Multi-turn recovery and long conversations are not measured.
- **Likely failure attribution:** Speech-versus-reasoning classification is indicative, not definitive.
- **LLM judge:** Automated evaluations can be incorrect and should be reviewed alongside transcripts and responses.
- **Pipeline-level evaluation:** Results reflect the complete voice-agent pipeline rather than an isolated model.
- **Fix suggestions:** LLM-generated recommendations are suggestions, not automatically applied changes.

## Quick Start

### 1. Clone the repository

```bash
git clone <repository-url>
cd VoiceCrashLab
```

### 2. Create a virtual environment

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and add the required Gnani (Timbre and Prisma) and Groq API credentials.

Never commit API keys or the `.env` file.

### 5. Run the application

Follow the configured application entry point and provide the target agent's API endpoint through the interface.

## Connect Your Own Agent

VoiceCrashLab is designed to evaluate external voice agents through a black-box integration.

Provide:

- Agent role and business context.
- Supported tasks and capabilities.
- Preferred language.
- API endpoint.

The evaluation pipeline sends generated caller audio to the target agent, processes its audio response, and evaluates the resulting transcripts.

Only connect agents running with synthetic or test data. Avoid agents connected to real customer information.

## Responsible Use

- Use synthetic test data only.
- Do not use real phone numbers, Aadhaar, PAN, or banking information.
- Do not submit real customer recordings.
- Do not connect agents that can perform actions on real customer accounts.

## Project Structure

```text
VoiceCrashLab/
│
├── app/                 # Application and API integration
├── scenarios/           # Scenario generation and validation
├── audio/               # Timbre, audio attacks, Prisma transcription
├── evaluator/           # Evaluation, judging, and scoring
├── data/
│   ├── benchmarks/      # Saved scenario suites
│   └── results/         # Evaluation results
│
├── run_crash_test.py    # Crash-test execution
├── requirements.txt
└── README.md
```

## Acknowledgements

Built using Gnani AI's **Timbre** and **Prisma** for the Great Indian AI Internship Challenge.

Also uses Python, FastAPI, and Groq-hosted LLMs.

## Author

**Vansh Mittal**

[LinkedIn](https://linkedin.com/in/vanshmittal18) · [GitHub](https://github.com/vanshhh18)
