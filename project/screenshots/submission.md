# Submission: Customer Support Chatbot with Amazon Bedrock

This project was implemented in two versions: initially a classic **Amazon Bedrock Flow** (visual canvas with Condition nodes and Prompt/Agent nodes) and an **AgentCore managed harness** (a single `system_prompt.txt` driving classification, routing, and tool use). Both implementations satisfy the same underlying requirement — classify a customer message, route it to the correct handling path, and either file a bug ticket, answer from the FAQ, or hand off to human support.

---

## Implement Classification and Routing

**Bedrock Flow version:** Classification and routing are handled by a dedicated classifier Prompt node at the top of the flow. This node reads the incoming customer message and outputs exactly one word — `bug`, `platform`, or `other` — with no punctuation or explanation, per its prompt instructions. That single-word output feeds into a Condition node, which uses exact string matching to branch the flow into three distinct paths. Each path terminates at its own separate Output node, satisfying the "no shared Output node across branches" constraint. The full flow diagram, the classifier prompt configuration, and the Condition node expressions are captured in `screenshots/`. No guardrail was configured, as none was required by the project instructions.

For the bug path specifically, instead of routing to an Agent node (the default suggested pattern), the bug branch routes to a Prompt node that collects and structures the bug details, which then flows into a Lambda function node (the same `create_bug_report` Lambda used elsewhere in the project) before reaching the flow's Output node. This substitutes the Agent-node pattern with a Prompt node + direct Lambda invocation, while preserving the same three-way classification and routing behavior the rubric requires.

**AgentCore harness version:** Classification and routing are done entirely through instructions in `system_prompt.txt` — there is no visual flow, no Condition node, and no separate classifier resource. The system prompt defines three categories (BUG REPORT, PLATFORM QUESTION, OTHER) with explicit, mutually exclusive criteria, and instructs the model to classify every incoming message into exactly one category before taking any action. Each category has its own dedicated behavior block in the prompt (its own rules, its own response constraints), which functions as the "distinct path" — the equivalent of a Condition-node branch, expressed in natural language rather than a graph edge. The harness's single response per turn always resolves to exactly one of these three behaviors, so no blending across categories occurs.

---

## Implement the Bug Report Path

**Bedrock Flow version:** The bug path is handled via a Prompt node (collecting description, steps to reproduce, and environment across turns) followed by a Lambda function node calling `create_bug_report`. This satisfies persistence of the ticket to the `bug-report-tool-stack-bug-reports` DynamoDB table.

**AgentCore harness version:** The bug-report route is defined entirely inside `system_prompt.txt` — there is no separate agent resource. The harness is configured (via `create_harness.py`) with a gateway attachment that lets it invoke the `create_bug_report` Lambda tool through the AgentCore Gateway. The system prompt requires the assistant to collect all three required fields — `description`, `stepsToReproduce`, and `environment` — asking for missing fields one at a time across the conversation, and explicitly forbids calling the tool until all three have been provided in the customer's own words. Once complete, the harness calls `create_bug_report`, and the resulting `ticketId` is relayed back to the customer.

**Evidence:**
- `system_prompt.txt` (submitted) — shows the bug-report route and its field-collection rules under the "BUG REPORT BEHAVIOR" section.
- A `chat.py` transcript of a live bug report conversation, showing the assistant asking follow-up questions for missing fields and the `[tool call] bugreports___create_bug_report` line appearing once all fields were collected. Captured by running:
  ```
  python chat.py | tee bug_report_transcript.txt
  ```
- Screenshot of the `bug-report-tool-stack-bug-reports` DynamoDB table, showing at least one item created by the chatbot during testing (included in submission — see attached screenshot).

---

## Implement Platform Question and Other Request Paths

**Bedrock Flow version:** The FAQ is embedded directly in a dedicated Prompt node, which the platform-question branch of the flow routes to after classification. This node answers only from the embedded FAQ content and is instructed to defer to human support when the FAQ doesn't cover the question. The "other" branch routes to a separate Prompt node that redirects the customer to the human support phone line without attempting to resolve the request.

**AgentCore harness version:** Both paths are defined as behavior blocks inside `system_prompt.txt`. The PLATFORM QUESTION block embeds the full FAQ content (via the `{{FAQ}}` placeholder, populated at harness-creation time from `online_shop_faq.md`) and restricts answers strictly to what the FAQ explicitly covers — a related-but-not-identical FAQ entry does not count as coverage, and the assistant is instructed to hand off to human support rather than guess when the FAQ is silent on specifics. The OTHER block handles anything that doesn't fit bug report or platform question criteria, redirecting the customer to the human support phone number without attempting to resolve the request itself.

**Evidence:** Already included in the earlier submission — screenshot of the FAQ Prompt node template (Flow version) showing the embedded FAQ content, and screenshots of test responses for a covered question, an uncovered question, and an other-request message.

---

## Implement the Testing and Evaluation

Both implementations were tested using an automated test suite run through Bedrock Evaluations with LLM-as-a-judge (`amazon.nova-pro-v1:0` as evaluator model, `Builtin.Correctness` metric).

**1. Naming difference:** The rubric refers to `flow-tests.json`. In the AgentCore harness implementation, this file is named `harness-tests.json` (copied from `harness-tests-template.json`), reflecting that it's testing the harness rather than a Bedrock Flow. Both files follow the same schema (`id`, `prompt`, `expected`) and serve the same evaluation purpose.

**2. Test coverage:** `harness-tests.json` contains multiple test cases spanning all three required routes — at least one bug-report test (including a multi-turn case testing partial-field collection), at least one platform-question test (including both an FAQ-covered case and an FAQ-uncovered edge case), and at least one other-request test.

**3. Pipeline execution:** `generate-eval-dataset.py` was run against the deployed harness (`python generate-eval-dataset.py --tests-json harness-tests.json`), producing `output_eval_dataset.jsonl`. This file was uploaded to the evaluation S3 bucket (`udacity-agentic-engineer-c1-eval-430894500097`), and a Bedrock Evaluation job was created and run against it using the AWS CLI (`aws bedrock create-evaluation-job`). The evaluation job results screenshot is included in the submission.

**4. Written observations:**

The first evaluation run scored 3/5 (0.6 average correctness) and surfaced two real defects:
- The bug-report path filed a ticket after collecting only the `description` field, skipping `stepsToReproduce` and `environment` entirely, despite the prompt stating all three were required.
- A platform question about an edge case not explicitly named in the FAQ (shipping to Antarctica) was answered by loosely generalizing from a related FAQ entry instead of being treated as uncovered and handed off to human support.

The system prompt was revised to explicitly forbid calling the tool with any inferred or guessed field, and to explicitly forbid generalizing from a related-but-not-identical FAQ entry — the FAQ must directly address the specific case asked about, or the assistant must hand off. A second round of testing also surfaced an unrelated infrastructure issue: the AgentCore harness had managed memory enabled by default, and because the evaluation script did not scope invocations by actor, the model was recalling a ticket ID from an earlier, unrelated evaluation run in a test that should have had no prior context. This was traced to an orphaned memory resource left behind after a harness delete/recreate cycle, and was resolved by deleting the harness (which cascades to its associated memory resource) and recreating it cleanly before the final evaluation run.

After these fixes and a clean harness recreation, the final evaluation run produced a correctness score close to 1, with no remaining tool-call premature-filing issues and no further FAQ over-generalization on the previously-failing test case.

**Evidence:**
- `harness-tests.json` (submitted).
- `output_eval_dataset.jsonl` (submitted).
- Screenshot of the Bedrock Evaluation job results page (included).
- This written observation (above).
