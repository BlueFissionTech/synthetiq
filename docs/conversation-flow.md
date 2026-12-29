# Conversation Flow Graphs

`BlueFission\SynthetIQ\Flow\ConversationFlow` models deterministic multi-turn
flows with explicit state, allowed intents, transitions, fallback recovery, and
completion state.

```php
use BlueFission\SynthetIQ\Flow\ConversationFlow;

$flow = ConversationFlow::fromArray(require 'sample_configs/conversation_flow.php');
$ai->setConversationFlow($flow);
```

Each state can define:

- `prompt`: operator or authoring guidance for the state.
- `allowed_intents`: intent labels permitted while the state is active.
- `transitions`: selected-intent labels mapped to next state ids.
- `fallback_intent`: a recovery intent used when input scores do not match
  allowed intents.
- `fallback`: a state id used when a selected intent does not have a transition.
- `complete`: whether reaching the state completes the flow.

During a turn, SynthetIQ lets the active flow constrain route scores before the
intent is selected. If a state specifies allowed intents but none match and
there is no `fallback_intent`, `constrainScores()` returns an empty score set.
SynthetIQ selects `unknown.intent` rather than retrying keyword matching or
reusing an intent from the previous turn. The normal unknown-intent response or
host fallback then handles the turn. Unrestricted or inactive flows continue
to preserve the original scores. After the response is chosen, the flow
advances by selected intent and writes diagnostics to the response envelope
under `flow`.

Flows can be reset, completed, or abandoned with:

```php
$ai->resetConversationFlow();
$ai->completeConversationFlow();
$ai->abandonConversationFlow();
```

This flow surface owns deterministic state routing only. Host runtimes own
storage, long-running task policy, and external side effects.
