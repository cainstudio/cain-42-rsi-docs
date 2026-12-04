# Capability model

A cross-org grant binds origin, target, agent, action, resource, amount, nonce, issue/expiry.
Attenuation is enforced by the origin policy at issue time and by the target trust scope at use
time. Replay is refused by a nonce registry. A grant is single-use.
