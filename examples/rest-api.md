# Plain HTTPS API (no MCP required)

Every endpoint takes `Authorization: Bearer sk_suited_...` (create a key at suitedforit.com -> Agents).

```bash
# who am I / connection check
curl -H "Authorization: Bearer $SUITED_KEY" https://suitedforit.com/agent/me

# career facts
curl -H "Authorization: Bearer $SUITED_KEY" https://suitedforit.com/agent/facts
curl -X POST -H "Authorization: Bearer $SUITED_KEY" -H "Content-Type: application/json" \
  -d '{"facts":[{"claim":"Led a squad of 4 across eng, design and data","category":"Experience"}]}' \
  https://suitedforit.com/agent/facts

# generate a tailored application (async; takes 2-4 minutes)
curl -X POST -H "Authorization: Bearer $SUITED_KEY" -H "Content-Type: application/json" \
  -d '{"job_description":"<full posting text>","company":"Acme","role":"Senior PM","include_letter":true}' \
  https://suitedforit.com/agent/generate
# -> {"job":"acme-xyz"}

# poll until done
curl -H "Authorization: Bearer $SUITED_KEY" https://suitedforit.com/agent/job/acme-xyz
# done -> { stage:"done", pkg:{ score, verdict, cv, cover, answers, documents:{ cv_pdf, letter_pdf } } }
# the documents links download in any browser, no auth, for 24h
```
