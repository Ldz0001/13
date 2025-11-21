# Intento — Quote Builder + P1 BI (static)

This bundle is a static front-end that includes the Quote Builder plus P1 BI additions:
- Profitability summary (Revenue, Profit, Margin %, Cost/attendee)
- Simple what-if preview (guest multiplier)
- Existing compare matrix and exports

## Run locally
```bash
python -m http.server 5173
# open http://localhost:5173/
```

## Notes
- All data is client-side; revenue/attendee fields are local inputs for now.
- The P1 logic modules are included and backend-ready.