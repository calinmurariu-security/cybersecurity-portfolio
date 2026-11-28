# 03 - EDR Endpoint Protection

## Objective

Configure and observe an enterprise endpoint protection platform: policies, detection events and application control on a managed endpoint.

## Environment and tools

- Bitdefender GravityZone cloud console
- Managed Windows endpoint

## What I did

1. Reviewed endpoint protection policies in the GravityZone console.
2. Reviewed detection events in the dashboard: what was detected, on which endpoint, when, and what action the agent took.
3. Reviewed application control events, where executions are allowed or blocked per policy, with per-endpoint counts and timestamps.

## What I learned

- The difference between signature-based blocking and policy-driven application control.
- How an EDR console aggregates endpoint telemetry into investigable events.
- Policy tuning is a balance: too permissive leaves gaps, too strict breaks normal work.

## Screenshots

- `2-01-edr-policy.png` - GravityZone dashboard and policy view
- `3-02-edr-detection.png` - application control detection events

---

# 03 - Protectie EDR a endpointurilor

## Obiectiv

Configurarea si observarea unei platforme enterprise de protectie a endpointurilor: politici, evenimente de detectie si control al aplicatiilor pe un endpoint administrat.

## Mediu si unelte

- Consola cloud Bitdefender GravityZone
- Endpoint Windows administrat

## Ce am facut

1. Am analizat politicile de protectie a endpointurilor in consola GravityZone.
2. Am analizat evenimentele de detectie: ce a fost detectat, pe ce endpoint, cand si ce actiune a luat agentul.
3. Am analizat evenimentele de application control, unde executiile sunt permise sau blocate conform politicii, cu contoare si timestampuri per endpoint.

## Ce am invatat

- Diferenta dintre blocarea pe baza de semnatura si controlul aplicatiilor prin politici.
- Cum agrega o consola EDR telemetria de pe endpointuri in evenimente investigabile.
- Ajustarea politicilor este un echilibru: prea permisiv lasa brese, prea strict blocheaza munca normala.
