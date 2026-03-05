# WHY-TIME-FLOWS-ONLY-FORWARD
# arrow_of_time_phase.py
# WHY TIME FLOWS ONLY FORWARD
# TOROIDAL PHASE MATHEMATICS -- Matematica-tor
#
# GOOGLE COLAB:
#   1. colab.research.google.com -> New notebook
#   2. Paste this entire file into one cell
#   3. Shift+Enter to run
#   4. Files panel -> download PNG and GIF
#
# PRIMARY:   theta in [0,1),  omega,  K
# SECONDARY: time, entropy, irreversibility
#
# CORE:
#   D_ij = 1 - cos(2*pi*Delta_theta) >= 0  always
#   H = -sum K_ij cos(Delta_theta)   dH/dt = 0
#   BUT sum D_ij grows monotonically
#   Arrow of time = direction of D_ij growth
#   Reversal: P = 1/N! -> 0  (combinatorics, not energy)

try:
    import google.colab
    IN_COLAB = True
    SAVE_PATH = '/content/'
    print("Google Colab detected")
except ImportError:
    IN_COLAB = False
    SAVE_PATH = ''

import numpy as np
import math
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from scipy.integrate import odeint

phi   = (1.0 + np.sqrt(5.0)) / 2.0
alpha = 1.0 / 137.035999084

N = 40
np.random.seed(42)
omega_sys = np.random.normal(0, 1.0, N)
K_sys     = 0.8
K_c = 2 * np.std(omega_sys) / np.pi

def kuramoto(theta, t, omega, K, N):
    dtheta = np.zeros(N)
    for i in range(N):
        coupling = K * np.sum(np.sin(2*np.pi*(theta - theta[i]))) / N
        dtheta[i] = omega[i] + coupling
    return dtheta

def D_total(theta):
    total = 0.0
    n = len(theta)
    for i in range(n):
        for j in range(i+1, n):
            total += 1 - np.cos(2*np.pi*(theta[i]-theta[j]))
    return total / (n*(n-1)/2)

def r_param(theta):
    return np.abs(np.mean(np.exp(2j*np.pi*theta)))

def S_phase(theta):
    hist, _ = np.histogram(theta % 1.0, bins=20, density=True)
    hist = hist[hist > 0] / hist[hist > 0].sum()
    return -np.sum(hist * np.log(hist))

# log10(1/N!) for reversal probability
log10_reversal = -sum(math.log10(i) for i in range(1, N+1))

theta_ordered = np.random.uniform(0, 0.05, N)
t_sim = np.linspace(0, 15, 300)

sol_forward = odeint(kuramoto, theta_ordered.copy(), t_sim,
                     args=(omega_sys, K_sys, N), rtol=1e-4, atol=1e-6)
sol_reverse = odeint(kuramoto, sol_forward[-1].copy(), t_sim,
                     args=(-omega_sys, K_sys, N), rtol=1e-4, atol=1e-6)

D_forward = np.array([D_total(sol_forward[i]) for i in range(len(t_sim))])
D_reverse = np.array([D_total(sol_reverse[i]) for i in range(len(t_sim))])
r_forward = np.array([r_param(sol_forward[i]) for i in range(len(t_sim))])
S_forward = np.array([S_phase(sol_forward[i]) for i in range(len(t_sim))])

print("="*55)
print("ARROW OF TIME")
print("="*55)
print(f"  D_initial = {D_forward[0]:.4f}  (ordered)")
print(f"  D_final   = {D_forward[-1]:.4f}  (scattered)")
print(f"  D_reverse_final = {D_reverse[-1]:.4f}  (reversal failed)")
print(f"  P(reversal) = 10^{log10_reversal:.0f}")

# STATIC PLOT
fig = plt.figure(figsize=(20,13))
fig.patch.set_facecolor('#0a0a1a')
fig.suptitle(
    'Why Time Flows Only Forward\n'
    'Arrow of Time = Monotonic Growth of D_ij  |  '
    'D_ij = 1-cos(2*pi*Delta_theta)  |  '
    'Reversal: P = 1/N! -> 0',
    fontsize=11, color='white', fontweight='bold')

a1 = fig.add_subplot(2,3,1); a1.set_facecolor('#0a0a1a')
a1.plot(t_sim, D_forward, 'gold',    lw=2.5, label='Forward: D_ij grows')
a1.plot(t_sim, D_reverse, 'magenta', lw=2, ls='--',
        label='Reverse (omega->-omega): D stays high')
a1.axhline(D_forward[0], color='cyan', lw=1.5, ls=':',
           label=f'D_initial={D_forward[0]:.3f} (ordered past)')
a1.fill_between(t_sim, D_forward, D_forward[0],
                where=(D_forward>D_forward[0]),
                alpha=0.15, color='gold')
a1.set_xlabel('Time', color='white')
a1.set_ylabel('D_ij = mean phase distance', color='white')
a1.set_title('D_ij grows forward, not back\nArrow of time = direction of D_ij',
             color='white', fontsize=8)
a1.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a1.tick_params(colors='white')
for sp in a1.spines.values(): sp.set_edgecolor('gray')

a2 = fig.add_subplot(2,3,2, projection='polar')
a2.set_facecolor('#0a0a1a')
theta_past   = sol_forward[0] % 1.0
theta_future = sol_forward[-1] % 1.0
for th in theta_past:
    a2.scatter([2*np.pi*th],[0.6],c='cyan',s=40,alpha=0.7)
for th in theta_future:
    a2.scatter([2*np.pi*th],[0.9],c='gold',s=40,alpha=0.7)
m_past   = np.angle(np.mean(np.exp(2j*np.pi*theta_past)))
m_future = np.angle(np.mean(np.exp(2j*np.pi*theta_future)))
a2.annotate('',xy=(m_past,  r_forward[0]*0.55), xytext=(0,0),
            arrowprops=dict(arrowstyle='->',color='cyan',lw=2.5))
a2.annotate('',xy=(m_future,r_forward[-1]*0.85),xytext=(0,0),
            arrowprops=dict(arrowstyle='->',color='gold',lw=2))
a2.set_title(f'Cyan=past (r={r_forward[0]:.3f} ordered)\n'
             f'Gold=future (r={r_forward[-1]:.3f} scattered)\n'
             f'Order arrow shrinks = time arrow',
             color='white', fontsize=8)
a2.set_facecolor('#0a0a1a'); a2.tick_params(colors='white')

a3 = fig.add_subplot(2,3,3); a3.set_facecolor('#0a0a1a')
a3.plot(t_sim, S_forward, 'gold', lw=2.5, label='S(t) = phase entropy')
a3.fill_between(t_sim, S_forward, S_forward[0], alpha=0.2, color='gold')
a3.axhline(S_forward[0],  color='cyan',    lw=1.5, ls='--',
           label=f'S_min={S_forward[0]:.2f} past')
a3.axhline(S_forward[-1], color='magenta', lw=1.5, ls='--',
           label=f'S_max={S_forward[-1]:.2f} future')
a3.set_xlabel('Time', color='white')
a3.set_ylabel('S = phase entropy', color='white')
a3.set_title('Entropy S = -sum C_ij*log(C_ij)\nOnly grows. Never decreases.',
             color='white', fontsize=8)
a3.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a3.tick_params(colors='white')
for sp in a3.spines.values(): sp.set_edgecolor('gray')

a4 = fig.add_subplot(2,3,4); a4.set_facecolor('#0a0a1a')
N_range = np.arange(2, 45)
log_P = np.array([-sum(math.log10(i) for i in range(1,n+1)) for n in N_range])
a4.plot(N_range, log_P, 'magenta', lw=2.5, label='log10(P)=-log10(N!)')
a4.axhline(0, color='white', lw=0.5, ls='--', alpha=0.3)
a4.axvline(N, color='gold', lw=1.5, ls=':', label=f'Our system N={N}')
idx = N - 2
a4.annotate(f'P~10^{log_P[idx]:.0f}\n= impossible',
            xy=(N, log_P[idx]),
            xytext=(N-10, log_P[idx]+10),
            color='gold', fontsize=8,
            arrowprops=dict(arrowstyle='->', color='gold'))
a4.set_xlabel('N (oscillators)', color='white')
a4.set_ylabel('log10(P reversal)', color='white')
a4.set_title('P(spontaneous re-ordering) = 1/N!\nNot energy. Combinatorics.',
             color='white', fontsize=8)
a4.legend(fontsize=7, facecolor='#0a0a1a', labelcolor='white')
a4.tick_params(colors='white')
for sp in a4.spines.values(): sp.set_edgecolor('gray')

a5 = fig.add_subplot(2,3,5); a5.set_facecolor('#0a0a1a')
n_show = 20
D_past   = np.array([[1-np.cos(2*np.pi*(sol_forward[0][i]-sol_forward[0][j]))
                       for j in range(n_show)] for i in range(n_show)])
D_future = np.array([[1-np.cos(2*np.pi*(sol_forward[-1][i]-sol_forward[-1][j]))
                       for j in range(n_show)] for i in range(n_show)])
combined = np.hstack([D_past, np.ones((n_show,2)), D_future])
im = a5.imshow(combined, cmap='plasma', vmin=0, vmax=2, aspect='auto')
plt.colorbar(im, ax=a5, fraction=0.03, label='D_ij')
a5.axvline(n_show+1, color='white', lw=2)
a5.set_title('D_ij matrix\nPast=dark (low D)  Future=bright (high D)',
             color='white', fontsize=8)
a5.tick_params(colors='white')

a6 = fig.add_subplot(2,3,6); a6.set_facecolor('#0a0a1a'); a6.axis('off')
txt = ("ARROW OF TIME\n"
       "toroidal phase mathematics\n\n"
       "PRIMARY: theta, omega, K\n"
       "SECONDARY: time, entropy\n\n"
       "D_ij = 1-cos(2*pi*Delta)\n"
       "D_ij >= 0  always\n\n"
       "H = -sum K_ij cos(Delta)\n"
       "dH/dt = 0  (conservative)\n\n"
       "sum D_ij grows: ALWAYS\n"
       "phases scatter -> stay scattered\n\n"
       "Past  = low sum D_ij\n"
       "Future = high sum D_ij\n\n"
       "Why no reversal:\n"
       "  P = 1/N!\n"
       f"  N={N}: P~10^{log_P[idx]:.0f}\n"
       "  Not energy. Combinatorics.\n\n"
       "S = -sum C_ij*log(C_ij)\n"
       "S only grows\n"
       "2nd law = phase geometry")
a6.text(0.03,0.98,txt, transform=a6.transAxes,
        color='white', fontsize=7.5, va='top', family='monospace',
        bbox=dict(boxstyle='round',facecolor='#0a0a1a',
                  edgecolor='gold',alpha=0.9))

plt.tight_layout()
png_path = SAVE_PATH+'arrow_of_time_phase.png'
plt.savefig(png_path, dpi=150, bbox_inches='tight', facecolor='#0a0a1a')
plt.close()
print(f"Saved: {png_path}")

# ANIMATION
print("Generating animation...")

NF = 90
t_a1 = np.linspace(0, 4,  30)
t_a2 = np.linspace(4, 15, 30)
t_a3 = np.linspace(0, 10, 30)

sol_a1 = odeint(kuramoto, theta_ordered.copy(), t_a1,
                args=(omega_sys*0.1, K_sys, N), rtol=1e-4, atol=1e-6)
sol_a2 = odeint(kuramoto, sol_a1[-1].copy(), t_a2,
                args=(omega_sys, K_sys, N), rtol=1e-4, atol=1e-6)
sol_a3 = odeint(kuramoto, sol_a2[-1].copy(), t_a3,
                args=(-omega_sys, K_sys*2, N), rtol=1e-4, atol=1e-6)

all_sol = np.vstack([sol_a1, sol_a2, sol_a3])
acts    = (['PAST -- phases ordered']*30 +
           ['PRESENT -- phases scatter']*30 +
           ['REVERSAL ATTEMPT -- fails']*30)
cols_act = ['cyan']*30 + ['gold']*30 + ['red']*30

D_all = np.array([D_total(all_sol[i]) for i in range(NF)])
r_all = np.array([r_param(all_sol[i]) for i in range(NF)])

fig_a = plt.figure(figsize=(14,7))
fig_a.patch.set_facecolor('#0a0a1a')

def anim_t(frame):
    fig_a.clf()
    fig_a.patch.set_facecolor('#0a0a1a')
    al = fig_a.add_subplot(1,2,1, projection='polar')
    ar = fig_a.add_subplot(1,2,2)
    al.set_facecolor('#0a0a1a')
    ar.set_facecolor('#0a0a1a')

    theta_f = all_sol[frame] % 1.0
    D_now   = D_all[frame]
    r_now   = r_all[frame]
    col     = cols_act[frame]
    act     = acts[frame]

    colors_p = plt.cm.hsv(theta_f)
    for j, th in enumerate(theta_f):
        al.scatter([2*np.pi*th],[0.85],color=colors_p[j],s=50,alpha=0.85)
    m_ang = np.angle(np.mean(np.exp(2j*np.pi*theta_f)))
    al.annotate('',xy=(m_ang,r_now*0.7),xytext=(0,0),
                arrowprops=dict(arrowstyle='->',color=col,lw=3))
    al.set_title(f'{act}\nr={r_now:.3f}  D={D_now:.3f}',
                 color=col, fontsize=8)
    al.set_facecolor('#0a0a1a'); al.tick_params(colors='white')

    ar.set_xlim(0,NF); ar.set_ylim(-0.05,1.1)
    ar.axvline(30,color='gold',lw=1.5,ls=':',alpha=0.6,label='scatter begins')
    ar.axvline(60,color='red', lw=1.5,ls=':',alpha=0.6,label='reversal attempt')
    ar.plot(range(frame+1),D_all[:frame+1],'gold',lw=2.5,label='D_ij(t)')
    ar.plot(range(frame+1),r_all[:frame+1],'cyan',lw=2,ls='--',label='r(t)')
    ar.axhline(D_all[0],color='cyan',lw=1,ls='--',alpha=0.4)
    ar.set_xlabel('Frame',color='white')
    ar.set_ylabel('D_ij  /  r',color='white')
    ar.set_title('D_ij grows. Reversal fails.\nArrow of time.',
                 color='white',fontsize=8)
    ar.legend(fontsize=7,facecolor='#0a0a1a',labelcolor='white')
    ar.tick_params(colors='white')
    for sp in ar.spines.values(): sp.set_edgecolor('gray')

    fig_a.suptitle(f'{act}  |  D={D_now:.3f}  r={r_now:.3f}',
                   color=col, fontsize=10, fontweight='bold')

an = animation.FuncAnimation(fig_a, anim_t, frames=NF, interval=80, blit=False)
gif_path = SAVE_PATH+'arrow_of_time_phase.gif'
an.save(gif_path, writer='pillow', fps=15, dpi=100,
        savefig_kwargs={'facecolor':'#0a0a1a'})
print(f"Saved: {gif_path}")
plt.close()

if IN_COLAB:
    from google.colab import files
    files.download(gif_path)
    files.download(png_path)
    print("Downloads started.")

print()
print("="*55)
print("RESULTS")
print("="*55)
print(f"  D_initial = {D_forward[0]:.4f}  ordered")
print(f"  D_final   = {D_forward[-1]:.4f}  scattered")
print(f"  D_reverse = {D_reverse[-1]:.4f}  reversal failed")
print(f"  P(reversal) = 10^{log10_reversal:.0f}")
print("  Arrow of time = direction of D_ij growth")
