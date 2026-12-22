# Attestation: what a node hashes and signs

Gatewayz records one receipt for every request it routes to a community
node. A receipt holds hashes and token counts, never the prompt or the
response. A node may also sign its response, so the gateway can check the
node's own claim about what it served. `gpu_node_agent.py --attest-proxy`
does this for you; this file specifies it for anyone writing their own.

## Hashing

```python
canonical_json(value) = json.dumps(value, sort_keys=True, separators=(",", ":"))
sha256_hex(text)       = sha256(text.encode("utf-8")).hexdigest()

hash_prompt(messages)        = sha256_hex(canonical_json(messages))
hash_response(response_text) = sha256_hex(response_text)
```

- `messages` is the exact OpenAI-format list Gatewayz sends to the node
  (a list of `{"role": ..., "content": ...}` objects, in the order sent).
- `response_text` is the assistant's final message content as a plain
  string.
- **If a request asks for more than one completion, only `choices[0]`
  counts.** `response_text` is `choices[0].message.content` alone (`""` if
  absent). Do not concatenate the choices.
- **Non-ASCII characters are escaped.** `json.dumps` defaults to
  `ensure_ascii=True`, and both sides rely on it. In another language,
  reproduce the same bytes: keys sorted lexicographically, no spaces after
  `:` or `,`, and every non-ASCII character written as a `\uXXXX` escape
  with lowercase hex.

A node whose hashes differ from the gateway's by one byte never has a
signature verified.

## Response attestation header

A node may sign its response and return the signature in the
`X-Gatewayz-Attestation` response header. It is recommended, not required,
at testnet stage. Gatewayz verifies it against the provider's registered
payout wallet address (standard `personal_sign` recovery). Unattested work
is still recorded and still eligible for payout, and is spot-checked more
often.

The message signed is this exact string, joined with `|`, with no extra
whitespace:

```
{billing_ref}|{model}|{prompt_hash}|{response_hash}|{prompt_tokens}|{completion_tokens}
```

- `billing_ref`: Gatewayz's per-request reference. The node receives it as
  the `X-Gatewayz-Request-Id` request header on the call from Gatewayz.
- `model`: the bare model id, without the `community/` prefix (for example
  `llama-3.1-8b-instruct`).
- `prompt_tokens`, `completion_tokens`: plain base-10 integers, as reported
  in the response's `usage` object.

Sign with the payout wallet's key (`Account.sign_message(encode_defunct(text=message))`
with `eth_account` in Python, or `personal_sign` in any wallet library) and
set the hex signature, with its `0x` prefix, as the header value.

## Heartbeat signature

A heartbeat may carry `"signature": {"ts": <unix seconds>, "value": "0x..."}`,
a signature by the payout wallet over:

```
gatewayz-heartbeat:{node_id}:{ts}
```

The gateway counts it only if it is valid and `ts` is within 300 seconds of
its own clock. An invalid, stale or missing signature never fails the
heartbeat; the heartbeat is just not attested.

## Known limitation (v1)

Only non-streaming responses can carry an attestation. Streamed responses
are still recorded and still eligible for payout.
