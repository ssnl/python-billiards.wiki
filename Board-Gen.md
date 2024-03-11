## Velocity distn

0.25 still + 0.75 * 
![image](https://github.com/ssnl/python-billiards/assets/5674597/203247ca-9961-4771-afdd-112c8a150c81)

```py

vel_mag = np.exp(np.random.randn(1000) * 1 - 0.75)
vel_mag = np.minimum(vel_mag, 3.25)
vel_mag = 0.8 * vel_mag + np.random.rand(1000) * 3.25 * 0.2
```

## #balls distn
![image](https://github.com/ssnl/python-billiards/assets/5674597/59b8fae4-0974-4084-b7b5-59b0d680f0cb)
```py
import matplotlib.pyplot as plt

ball_num = np.arange(1, 31)
p_stop = np.maximum(
    (1 - np.exp(-(ball_num - 1) * 0.2)) * (0.45 - 0.05) + 0.05,
    0,
)

pdf = []

p = 1
for ii in range(p_stop.shape[0]):
    pdf.append(p * p_stop[ii])
    p = p * (1 - p_stop[ii])

plt.plot(ball_num, p_stop, label='Pr[stop]')
plt.plot(ball_num, pdf, label='PDF')
plt.axvline((ball_num * pdf).sum(), color='red', label=f'Expectation = {(ball_num * pdf).sum():.2g}')
plt.xlabel('# existing balls')

plt.legend()
```
