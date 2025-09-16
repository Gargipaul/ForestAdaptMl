# MODEL

## Decision rule
Agents cooperate with probability \( P(\mathrm{coop}_i)=\sigma(\beta[U_C(i)-U_D(i)]) \), where \( \sigma(x)=1/(1+e^{-x}) \).

## Payoffs
Let \( f \) be the coalition fraction. If \( f \ge \tau \) (threshold), global benefit \(= b_{\text{high}} \); else \( b_{\text{low}} \).
For agent \(i\):
- \( U_D(i) = b(f_{\text{without }i}) \)
- \( U_C(i) = b(f_{\text{with }i}) - \max(0,c_i - s_i) + \pi \)

### Policy levers (simple ABM)
- Keystone subsidies: a fraction of agents receive subsidy \(s_i\).
- Diplomacy (one-time at step \(t_d\)): \( b_{\text{low}} \leftarrow b_{\text{low}}+\Delta b \), \( c \leftarrow \max(0,c-\Delta c) \).
- Other knobs: side payment \( \pi \), choice sharpness \( \beta \).
Default threshold \( \tau = 0.55 \).
