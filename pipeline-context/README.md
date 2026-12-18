# Pipeline Context Storage

This directory holds the persistent state of the job pipeline:
- Offers of the searches followed on the offer hub (`offers.jsonl`)
- Triage scores, rankings, queue/stack, and choices (`state.json`)
- Pipeline settings (`settings.json`)
- Routine canvas configuration (`routine.json`)

The state is synchronized with this repository rather than stored in ephemeral Docker instances.
