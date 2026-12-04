# Evidence interoperability

Envelope binds request, decision, execution and observation by digest, signs the whole body, and
reports dimensions separately: integrity, authenticity, event truth (`NOT_ESTABLISHED`), independent
witness (`NONE`), operator independence (`NOT_CLAIMED`). Tampering invalidates; an execution/observation
conflict is DISPUTED.
