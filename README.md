Приложение A. Аннотированный программный код
А.1. Аналитические расчеты для анализа устойчивости моделей
Для упрощенной системы «два конкурента – один ареал миграции» листинг программы на языке Python:
from sympy import *
r,beta,gamma=symbols("r beta gamma", positive=True, real=True)
x1,x2,x3 = symbols("x1 x2 x3", positive=True, real=True)        
dx1=x1-x1**2-r*x1*x3+beta*x2-gamma*x1
dx2=x2-x2**2+gamma*x1-beta*x2
dx3=x3-x3**2-r*x1*x3
sol1=solve((dx1,dx2,dx3),(x1,x2,x3))
print(sol1)

1) Пусть y=0, тогда:
from sympy import *
from IPython.display import display
# Инициализация переменных
x3 = 0
r, beta, gamma_ = symbols("r beta gamma", positive=True, real=True)
x1, x2 = symbols("x1 x2", positive=True, real=True)
# Уравнения
dx1 = x1 - x1**2 - r*x1*x3 + beta*x2 - gamma_*x1
dx2 = x2 - x2**2 + gamma_*x1 - beta*x2

# Решение системы
sol1 = solve((dx1, dx2), (x1, x2))
# Отображение результата с помощью IPython.display
for s in sol1:
    display(s)
 

А.2. Поиск коэффициентов детерминированных моделей с помощью дифференциальной эволюции 
#загрузка библиотек
import numpy as np
from scipy.integrate import odeint
from scipy.optimize import differential_evolution
import matplotlib.pyplot as plt
import tkinter as tk
from importlib import reload
plt = reload(plt)

# Класс для универсальной модели
class UniversalModel:
    def __init__(self, model_name, args=None):
        self.model_name = model_name
        self.args = args if args is not None else {}

    def model(self, y, t):
        """Универсальная модель для решения системы дифференциальных уравнений"""
        if self.model_name == "2c2r":
            return self._model_2c2r(y, t)
        elif self.model_name == "2c1r":
            return self._model_2c1r(y, t)
        elif self.model_name == "prps":
            return self._model_prps(y, t)
        elif self.model_name == "2prp":
            return self._model_2prp(y, t)
        elif self.model_name == "2pr2p":
            return self._model_2pr2p(y, t)
        elif self.model_name == "2p2r2p":
            return self._model_2p2r2p(y, t)
        elif self.model_name == "3c3r":
            return self._model_3c3r(y, t)
        elif self.model_name == "3c2r":
            return self._model_3c2r(y, t)
        else:
            raise ValueError("Недопустимая модель. Выберите верное значение")

#функции (методы класса), содержащие системы уравнений
def _model_2c2r(self, y, t):
        """Модель 2c2r: 2 конкурента-2 ареала миграции"""
        a1, a2, a3, a4, p11, p22, p33, p44, p13, p31, beta, gamma, epsilon, delta = map(
            self.args.get,
            ["a1", "a2", "a3", "a4", "p11", "p22", "p33", "p44", "p13", "p31", "beta", "gamma", "epsilon", "delta"],
        )
        x1, x2, x3, x4 = y
        dx1 = a1 * x1 - p11 * x1**2 - p13 * x1 * x3 + beta * x2 - gamma * x1
        dx2 = a2 * x2 - p22 * x2**2 + gamma * x1 - beta * x2
        dx3 = a3 * x3 - p33 * x3**2 - p31 * x1 * x3 + epsilon * x4 - delta * x3
        dx4 = a4 * x4 - p44 * x4**2 + delta * x3 - epsilon * x4
        return [dx1, dx2, dx3, dx4]

"""Аналогичным образом записываются остальные системы"""

def solve(self, init, t_max, num_points):
        """Решение системы дифференциальных уравнений"""
        t = np.linspace(0, t_max, num_points)
        sol = odeint(self.model, init, t)
        return sol, t

def eval_model(model_name, P, init, t_max, num_points):
    """Функция для оценки модели"""
    if model_name == "2c2r":
        args = {
            "a1": P[0], "a2": P[1], "a3": P[2], "a4": P[3],
            "p11": P[4], "p22": P[5], "p33": P[6], "p44": P[7],
            "p13": P[8], "p31": P[9], "beta": P[10], "gamma": P[11],
            "epsilon": P[12], "delta": P[13]
        }
    elif 
        """выбор модели с соответствующими аргументами"""

else:
        raise ValueError("Недопустимая модель...")

    model = UniversalModel(model_name, args)
    sol, t = model.solve(init, t_max, num_points)
    return sol, t,args


def fit_evo(w, model_name, init, t_max, num_points):
    """Функция для оптимизации параметров модели
Критерием оптимальности является максимизация интеграла произведений функций, характеризующих плотности популяций"""
    sol, t,args = eval_model(model_name, w, init, t_max, num_points)
    p = np.array(sol)
    if model_name == "2c2r" or model_name == "prps" or model_name == "2prp":
        p1 = p[:, 0]; p2 = p[:, 1]; p3 = p[:, 2]; p4 = p[:, 3]
        px = p1 * p2 * p3 * p4
    elif model_name == "2c1r":
        p1 = p[:, 0]; p2 = p[:, 1]; p3 = p[:, 2]
        px = p1 * p2 * p3
    elif model_name == "2pr2p" or model_name == "3c2r":
        p1 = p[:, 0]; p2 = p[:, 1]; p3 = p[:, 2]; p4 = p[:, 3]; p5 = p[:, 4]
        px = p1 * p2 * p3 * p4 * p5
    elif model_name == "2p2r2p" or model_name == "3c3r":
        p1 = p[:, 0]; p2 = p[:, 1]; p3 = p[:, 2]; p4 = p[:, 3]; p5 = p[:, 4]; p6 = p[:, 5]
        px = p1 * p2 * p3 * p4 * p5 * p6
    error = np.trapz(px[-30:])
    if error <= 0:
        return 1000
    else:
        return error ** (-1)

# Функция для обработки выбора радиокнопки
def on_select():
    global model_name
    model_name = radio_var.get()
    selected_text = next(text for text, value in options if value == model_name)
    global selected_option_text  # Сохраняем текст в глобальную переменную
    selected_option_text = selected_text
    print(f"Выбрано: {selected_option_text} = {model_name}")

# Создаем главное окно
root = tk.Tk()
root.title("Выбор модели")

# Переменная для радиокнопок
radio_var = tk.StringVar(value="2c1r")  # Значение по умолчанию
model_name = radio_var.get()

# Опции для радиокнопок
options = [
    ("2 конкурента - 1 ареал миграции", "2c1r"),
    ("2 конкурента - 2 ареала миграции", "2c2r"),
    ("3 конкурента - 2 ареала миграции", "3c2r"),
    ("3 конкурента - 3 ареала миграции", "3c3r"),    
    ("2 жертвы - ареал миграции жертвы - хищник", "2prp"),
    ("2 жертвы - ареал миграции жертвы - 2 хищника", "2pr2p"),
    ("2 жертвы - 2 ареала миграции жертв - 2 хищника", "2p2r2p"),
    ("жертва - ареал миграции жертвы - хищник - суперхищник", "prps")    
]

# Размещаем радиокнопки на окне
for text, value in options:
    rb = tk.Radiobutton(root, text=text, variable=radio_var, value=value, command=on_select)
    rb.pack(anchor=tk.W)
    subscript_digits = {
    0: "₀",
    1: "₁",
    2: "₂",
    3: "₃",
    4: "₄",
    5: "₅",
    6: "₆",
    7: "₇",
    8: "₈",
    9: "₉"
}

def get_subscript_number(n):
    """Преобразует число в строку с подстрочными цифрами"""
    return "".join([subscript_digits[int(digit)] for digit in str(n)])

# Кнопка для запуска вычислений
def start_calculation():
    if model_name == "2c2r":
        num_params = 14
        init = [0.5, 0.5, 1, 0.7]
    elif model_name == "2c1r":
        num_params = 10
        init = [1, 1, 1]
    elif model_name=="prps":
        num_params = 15
        init = [2,1,0.7,0.5]
    elif model_name=="2prp":
        num_params = 16
        init = [0.5,0.5,1,2]
    elif model_name=="2pr2p":
        num_params = 24
        init = [0.5,0.5,1,2,7]
    elif model_name=="2p2r2p":
        num_params = 28
        init = [0.5,0.5,1,2,7,9]
    elif model_name=="3c3r":
        num_params = 24
        init = [0.5,0.5,1,2,0.7,0.9]
    elif model_name=="3c2r":
        num_params = 20
        init = [0.5,0.5,1,0.7,2]
    else:
        raise ValueError("Недопустимая модель...")

    bounds = [(0.3, 10) for _ in range(num_params)]
    x0 = [0 for _ in range(num_params)]

    # Оптимизация параметров
    res = differential_evolution(
        fit_evo, bounds, args=(model_name, init, 40, 1000), strategy='best1bin',
        maxiter=350, popsize=1, tol=0.1, mutation=(0.5, 1), recombination=0.5,
        seed=None, callback=None, disp=True, polish=True, init='latinhypercube', atol=0, updating='immediate', workers=1, constraints=(), integrality=None, vectorized=False
    )

    print(res)
    print(res.x)
# Решение для выбранной модели
    sol, t,args = eval_model(model_name, res.x, init, 40, 1000)
    print("Аргументы модели после оптимизации (args):", args)
    print("Состояния равновесия: ")
    for i in range(sol.shape[1]):
        print(f"x{get_subscript_number(i+1)} = {sol[-1,i]}")
    # Построение графиков
    #plt.figure()
    fig, ax = plt.subplots(figsize=(10, 6))
    for i in range(sol.shape[1]):
        plt.plot(t, sol[:, i], label=f"$x_{i+1}$")        
    plt.xlabel("$t$")
    plt.ylabel("Population")
    plt.title(f"Модель: {selected_option_text}")
    
    plt.legend(bbox_to_anchor=(1.1, 1.0), loc=1)
    plt.grid()
    plt.draw()
    plt.savefig(model_name + ".png", dpi=300)
    plt.show()

# Кнопка для запуска вычислений
button = tk.Button(root, text="Запустить вычисления", command=start_calculation)
button.pack()

# Запуск основного цикла обработки событий
root.mainloop()

Альтернативный код поиска оптимальных параметров моделей вида «n конкурентов – n ареалов миграции» для четного количества уравнений без учета трофических взаимодействий.
#загрузка необходимых библиотек
import numpy as np
from scipy.integrate import solve_ivp
from scipy.optimize import differential_evolution
import matplotlib.pyplot as plt
from itertools import combinations
# Счётчик прогонов программы для добавления номера к именам выходных файлов
def get_run_number(counter_file='run_counter.txt'):
    try:
        with open(counter_file, 'r') as f:
            run_number = int(f.read().strip())
    except (FileNotFoundError, ValueError):
        run_number = 1  # начальный номер, если файл не найден или повреждён
    next_number = run_number + 1
    with open(counter_file, 'w') as f:
        f.write(str(next_number))
    return run_number

# Получаем номер текущего прогона
run_num = get_run_number()

# ========== 1. Модель динамической системы ==========
def model(t, x, n, a, p_matrix, beta, gamma):
    dxdt = np.zeros(n)

    # Предположим, что связи только между нечётными и чётными индексами (например i и i+1)
    for i in range(0, n, 2):  # проходим по парам (0,1), (2,3), ...
        if i + 1 >= n:
            break
        j = i + 1  # Например, связь xi <-> xi+1
        dxdt[i] = a[i] * x[i] - p_matrix[i] * x[i] * x[j] + beta[i] * x[j] - gamma[i] * x[i]
        dxdt[j] = a[j] * x[j] - p_matrix[j] * x[j]**2 + gamma[i] * x[i] - beta[i] * x[j]

    return dxdt


# 2. Целевая функция для оптимизации на основе предположения о существовании случайного n-мерного положительного вектора, компоненты которого соответствуют приближенному состоянию равновесия
def objective_function(params, n, model, final_target, x0, t_span, t_eval):
    kolp = n + (n // 2) * (n // 2 - 1)
    a = params[:n]
    p_flat = params[n:n + kolp]
    beta = params[n + kolp:2 * n + kolp]
    gamma = params[2 * n + kolp:3 * n + kolp]

    # Восстанавливаем структуру p из flat-вектора
    p_matrix = np.zeros(n)
    p_matrix[:] = p_flat[:n]  
    sol = solve_ivp(
        fun=lambda t, x: model(t, x, n, a, p_matrix, beta, gamma),
        t_span=t_span,
        y0=x0,
        t_eval=t_eval,
        rtol=1e-4
    )
    if not sol.success:
        return float('inf')
    simulated = sol.y

    # Средняя ошибка по времени, без последних 50 точек
    error_per_time = np.linalg.norm(simulated - final_target[:, None], axis=0)
    mean_error = np.mean(error_per_time[:-50]) if len(error_per_time) > 50 else np.mean(error_per_time)

    return mean_error

# 3. Настройки: ввод количества уравнений и граничных значений параметров
n = int(input('n >= 4, n = '))

a_min, a_max = 0.1, 9
pg_min, pg_max = 0.01, 0.4
bg_min, bg_max = 0.01, 5.0

# Генерация целевых значений и начальных условий
final_target = np.random.uniform(1, a_max, size=n)
x0 = np.random.uniform(0.1, 2.0, size=n)
t_eval = np.linspace(0, 20, 200)
t_span = (0, 20)

# ========== 4. Границы параметров ==========
kolp = n + (n // 2) * (n // 2 - 1)
bounds = (
    [(a_min, a_max)] * n +
    [(pg_min, pg_max)] * kolp +
    [(bg_min, bg_max)] * n * 2
)

# ========== 5. Оптимизация ==========
print("Запуск дифференциальной эволюции...")

# Начальные параметры
max_attempts = 3  # максимальное количество попыток
initial_maxiter = 100  # начальное число итераций

result = None
for attempt in range(1, max_attempts + 1):
    print(f"\n--- Попытка {attempt} ---")
    print(f"Запуск с maxiter={initial_maxiter * attempt}")

    result = differential_evolution(
        func=lambda p: objective_function(p, n, model, final_target, x0, t_span, t_eval),
        bounds=bounds,
        strategy='best1bin',
        mutation=(0.5, 1.0),
        recombination=0.9,
        seed=4,
        maxiter=initial_maxiter * attempt,  # Увеличиваем с каждой попыткой
        popsize=2,
        tol=1e-2,
        disp=True,
        workers=1
    )

    if result.success:
        print("Успех! Оптимизация завершена успешно.")
        break
    else:
        print(f"Неудача. Увеличиваю maxiter для следующей попытки ({initial_maxiter * (attempt + 1)})...")

if not result.success:
    print("\nВсе попытки завершились неудачей. Рассмотрите изменение параметров.")

# ========== 6. Анализ результата ==========
print("\nРезультат оптимизации:")
print("Успех:", result.success)
print("Сообщение:", result.message)
print("Минимум целевой функции:", result.fun)

optimal_params = result.x
a_opt = optimal_params[:n]
p_opt = optimal_params[n:n + kolp]
beta_opt = optimal_params[n + kolp:2 * n + kolp]
gamma_opt = optimal_params[2 * n + kolp:3 * n + kolp]

# ========== 7. Визуализация траектории ==========
print("\nТраектории с найденными параметрами...")

# Восстановление матрицы p  
p_matrix_opt = np.zeros(n)
p_matrix_opt[:] = p_opt[:n]

sol = solve_ivp(
    fun=lambda t, x: model(t, x, n, a_opt, p_matrix_opt, beta_opt, gamma_opt),
    t_span=[0, 20],
    y0=x0,
    t_eval=t_eval
)

# Формирование имен файлов с номером прогона
results_file = f'Результаты {n//2} конкурента - {n//2} ареала миграции_{run_num}.txt'
traj_plot_file = f'trajectories_{n//2}-{n//2}_{run_num}.png'
phase_plot_file = f'phase_portraits_{n//2}-{n//2}_{run_num}.png'
phase_plot_3D_file = f'phase_portraits_3D_{n//2}-{n//2}_{run_num}.png'

# Сохранение графика временных траекторий
plt.figure(figsize=(12, 6))
for i in range(n):
    plt.plot(sol.t, sol.y[i], label=f'$x_{i+1}$')
for i in range(n):
    plt.axhline(y=final_target[i], color='gray', linestyle='--', alpha=0.5)
plt.xlabel('Время')
plt.ylabel('Значения переменных')
plt.title(f'Траектории модели "{n//2} конкурента - {n//2} ареала миграции" с найденными параметрами')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig(traj_plot_file)  # Сохраняем график
plt.show()

# Построение и сохранение фазовых портретов
fig = plt.figure(figsize=(18, 12))
indices = list(range(n))
combinations_of_3 = list(combinations(indices, 3))[:4]  # ограничим до 4 графиков

for idx, (i, j, k) in enumerate(combinations_of_3):
    ax = fig.add_subplot(2, 2, idx + 1, projection='3d')
    ax.plot(sol.y[i], sol.y[j], sol.y[k])
    ax.set_xlabel(f'x{i+1}')
    ax.set_ylabel(f'x{j+1}')
    ax.set_zlabel(f'x{k+1}')
    ax.set_title(f'Фазовый портрет: x{i+1}x{j+1}x{k+1}')

plt.suptitle(f'Фазовые портреты 3D системы "{n//2} конкурента - {n//2} ареала миграции"')
plt.tight_layout()
plt.savefig(phase_plot_3D_file)  # Сохраняем как изображение
plt.show()

fig = plt.figure(figsize=(18, 12))
indices = list(range(n))
combinations_of_2 = list(combinations(indices, 2))[:6]  #  ограничим до 6 графиков, иначе слишком много

for idx, (i, j) in enumerate(combinations_of_2):
    ax = fig.add_subplot(3, 2, idx + 1)
    ax.plot(sol.y[i], sol.y[j])
    ax.set_xlabel(f'x{i+1}')
    ax.set_ylabel(f'x{j+1}')
    
    ax.set_title(f'Фазовый портрет: x{i+1}x{j+1}')

plt.suptitle(f'Фазовые портреты системы "{n//2} конкурента - {n//2} ареала миграции"')
plt.tight_layout()
plt.savefig(phase_plot_file)  # Сохраняем как изображение
plt.show()

plt.close()

# ========== 8. Сохранение результатов ==========
# Сохранение результатов в текстовый файл
with open(results_file, 'w') as f:
    np.set_printoptions(precision=6, suppress=True)
    f.write(f"Модель {n//2} конкурента - {n//2} ареала миграции\n")
    f.write("========== ОПТИМИЗАЦИЯ ЗАВЕРШЕНА ==========\n")
    f.write(f"Успех: {result.success}\n")
    f.write(f"Сообщение: {result.message}\n")
    f.write(f"Минимум целевой функции: {result.fun:.6f}\n\n")

    f.write("===== ОПТИМАЛЬНЫЕ ПАРАМЕТРЫ =====\n")
    f.write(f"a = {np.array2string(a_opt)}\n")
    f.write(f"p = {np.array2string(p_opt)}\n")
    f.write(f"beta = {np.array2string(beta_opt)}\n")
    f.write(f"gamma = {np.array2string(gamma_opt)}\n\n")

    f.write("===== РЕЗУЛЬТАТЫ МОДЕЛИРОВАНИЯ =====\n")
    f.write(f"Финальные значения модели: {np.array2string(sol.y[:, -1])}\n")
    f.write(f"Целевые значения (final_target): {np.array2string(final_target)}\n")
    f.write(f"Начальные условия (x0): {np.array2string(x0)}\n")

Аналогичным образом проводятся расчеты для обобщенных моделей вида «n конкурентов – n–1 ареалов миграции» для нечетного количества уравнений без учета трофических взаимодействий.
# ========== Модель динамической системы ==========
def model(t, x, n, a, p_matrix, beta, gamma):
    dxdt = np.zeros(n)
    
    # Предположим, что связи только между нечётными и чётными индексами (например i и i+1)
    for i in range(0, n-1, 2):  # проходим по парам (0,1), (2,3), ...
        if i + 1 >= n:
            break
        j = i + 1  # Например, связь xi <-> xi+1
        dxdt[i] = a[i] * x[i] - p_matrix[i] * x[i] * x[j] + beta[i] * x[j] - gamma[i] * x[i]
        dxdt[j] = a[j] * x[j] - p_matrix[j] * x[j]**2 + gamma[i] * x[i] - beta[i] * x[j]
    dxdt[n-1] = a[n-1] * x[n-1] - p_matrix[n-1] * x[n-1] * x[n-1]
    return dxdt


А.3. Построение траекторий детерминированных моделей
Приведем код для анализа параметров модели «два конкурента – два ареала миграции».
#загрузка библиотек
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
from ipywidgets import interact, widgets

# Определение функции, описывающей систему дифференциальных уравнений
def model(X, t, a1, a2, a3, a4, p11, p22, p33, p44, p13, p31, beta, gamma, epsilon, delta):
    x1, x2, x3, x4 = X
    dx1dt = a1 * x1 - p11 * x1**2 - p13 * x1 * x3 + beta * x2 - gamma * x1
    dx2dt = a2 * x2 - p22 * x2**2 + gamma * x1 - beta * x2
    dx3dt = a3 * x3 - p33 * x3**2 - p31 * x1 * x3 + epsilon * x4 - delta * x3
    dx4dt = a4 * x4 - p44 * x4**2 + delta * x3 - epsilon * x4
    return [dx1dt, dx2dt, dx3dt, dx4dt]

# Определение начальных условий
X0 = [1.0, 1.5, 2.5, 0.5]

# Определение временного интервала
t = np.linspace(0, 30, 500)

# Интерактивная функция для изменения параметров и отображения графика
@interact(a1=widgets.FloatSlider(min=0, max=10, step=0.1, value=1),
          a2=widgets.FloatSlider(min=0, max=10, step=0.1, value=1),
          a3=widgets.FloatSlider(min=0, max=10, step=0.1, value=1),
          a4=widgets.FloatSlider(min=0, max=10, step=0.1, value=1))
def plot_trajectories(a1, a2, a3, a4):
    
    #При параметрах a1=7.95647663, a2=9.28205785, a3=9.51142773, a4=0.73477704 нет равновесия
    #При параметрах a1=6, a2=6, a3=8, a4=7.5 есть равновесие x1=4.6, x2=6.9, x3=2.4, x4=1.7
    p11, p22, p33, p44 = 0.32170442, 0.31413682, 1.20356763, 6.82331783
    p13, p31 = 4.21218961, 0.49877853
    beta, gamma = 7.10704301, 4.86495061
    epsilon, delta = 9.46318053, 9.34270523
    
    # Решение системы дифференциальных уравнений
    sol = odeint(model, X0, t, args=(a1, a2, a3, a4, p11, p22, p33, p44, p13, p31, beta, gamma, epsilon, delta))
    print(sol[-1][0], sol[-1][1], sol[-1][2], sol[-1][3])
    
# Отображение графика
    fig, ax = plt.subplots(figsize=(10, 6))
    ax.plot(t, sol[:, 0], label='x1')
    ax.plot(t, sol[:, 1], label='x2')
    ax.plot(t, sol[:, 2], label='x3')
    ax.plot(t, sol[:, 3], label='x4')
    ax.set_xlabel('Time')
    ax.set_ylabel('Population')
    ax.legend()
    plt.show()

Рассмотрим далее код для трехмерной модели «два конкурента – один ареал миграции», в котором подлежат варьированию все параметры.
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
from ipywidgets import interact, widgets

# Функция для вычисления производных
def model(population, t, a1, p11, p13, beta2, gamma1, a2, p22, gamma2, beta1, a3, p33, p31):
    x1, x2, x3 = population    
    dx1_dt = a1 * x1 - p11 * x1**2 - p13 * x1 * x3 + beta2 * x1 * x2 - gamma1 * x1**2
    dx2_dt = a2 * x2 - p22 * x2**2 + gamma2 * x1 * x2 - beta1 * x2**2
    dx3_dt = a3 * x3 - p33 * x3**2 - p31 * x1 * x3
    
    return [dx1_dt, dx2_dt, dx3_dt]

# Интервалы для слайдеров
@interact(
a1 = widgets.FloatSlider(value=0.4, min=0, max=10, step=0.1, description='$a_1$', continuous_update=False),
p11 = widgets.FloatSlider(value=0.01, min=0, max=1, step=0.01, description='$p_{11}$', continuous_update=False),
p13 = widgets.FloatSlider(value=0.02, min=0, max=1, step=0.01, description='$p_{13}$', continuous_update=False),
beta2 = widgets.FloatSlider(value=0.03, min=0, max=10, step=0.1, description='$ \u03B2_2 $', continuous_update=False),
gamma1 = widgets.FloatSlider(value=0.05, min=0, max=10, step=0.1, description='$ \u03B3_1 $', continuous_update=False),
a2 = widgets.FloatSlider(value=0.35, min=0, max=10, step=0.1, description='$a_2$', continuous_update=False),
p22 = widgets.FloatSlider(value=0.015, min=0, max=1, step=0.01, description='$p_{22}$', continuous_update=False),
gamma2 = widgets.FloatSlider(value=0.025, min=0, max=10, step=0.1, description='$ \u03B3_2 $', continuous_update=False),
beta1 = widgets.FloatSlider(value=0.08, min=0, max=10, step=0.1, description='$ \u03B2_1 $', continuous_update=False),
a3 = widgets.FloatSlider(value=0.45, min=0, max=10, step=0.1, description='$a_3$', continuous_update=False),
p33 = widgets.FloatSlider(value=0.012, min=0, max=1, step=0.01, description='$p_{33}$', continuous_update=False),
p31 = widgets.FloatSlider(value=0.018, min=0, max=1, step=0.01, description='$p_{31}$', continuous_update=False))

# Функция для отображения графика
def plot_populations(a1, p11, p13, beta2, gamma1, a2, p22, gamma2, beta1, a3, p33, p31):
    # Начальные условия
    initial_conditions = [2.0, 1.5, 2.5]
    
    # Время моделирования
    t = np.linspace(0, 50, 1000)
    
    # Решение системы дифференциальных уравнений
    solution = odeint(model, initial_conditions, t, args=(a1, p11, p13, beta2, gamma1, a2, p22, gamma2, beta1, a3, p33, p31))
    
    # Разделение решений на компоненты
    x1_sol = solution[:, 0]
    x2_sol = solution[:, 1]
    x3_sol = solution[:, 2]
    
    # Очистка текущего графика перед перерисовкой
    #plt.clf()
    
    # Построение графиков
    plt.figure(figsize=(10, 6))
    plt.plot(t, x1_sol, label='Первая популяция')
    plt.plot(t, x2_sol, label='Вторая популяция')
    plt.plot(t, x3_sol, label='Третья популяция')
    plt.xlabel('Время')
    plt.ylabel('Численность популяции')
    plt.title('Динамика численности популяций')
    plt.legend()
    plt.grid(True)
    plt.show()


А.4. Визуализация решений на фазовой плоскости и в неотрицательном ортанте пространства
Рассмотрим двумерную и трехмерную визуализацию на примере модели «два конкурента – два ареала миграции».
import numpy as np
from ode_plus import ode_p as ode
from scipy.optimize import differential_evolution
import matplotlib.pyplot as plt

class ode_model:
    def __init__(self, args = None):
        self.args = args
        self.states = None       
        
    def eq(self,t,y):
        pass
    
    def set_solver(self, solver):
        self.states = solver
    
    def __call__(self,t,y):
        return self.eq(t,y)

class model_eco_4d(ode_model):
    def eq(self, t, y):
        a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta = map(self.args.get, "a1 a2 a3 a4 p11 p22 p33 p44 p13 p31 beta gamma epsilon delta".split())
                
        x1,x2,x3,x4 = y
        
        dx1=a1*x1-p11*x1**2-p13*x1*x3+beta*x2-gamma*x1
        dx2=a2*x2-p22*x2**2+gamma*x1-beta*x2
        dx3=a3*x3-p33*x3**2-p31*x1*x3+epsilon*x4-delta*x3
        dx4=a4*x4-p44*x4**2+delta*x3-epsilon*x4
          
        return [dx1,dx2,dx3,dx4]
    
    def regulate(self, P):
        pass
    
    @property
    def current_time(self): return self.states.t


def eval_eco_4d(P = list(np.ones(14)), init = [0.5,0.5,1,0.7]):  
    model = model_eco_4d(args = {"a1":    P[0],
                                 "a2":    P[1],
                                 "a3":    P[2],
                                 "a4":    P[3],
                                 "p11":    P[4],
                                 "p22":    P[5],
                             "p33":     P[6],
                             "p44":     P[7],
                                 "p13": P[8],
                              "p31":     P[9],
                              "beta": P[10], 
                              "gamma": P[11], 
                              "epsilon": P[12],
                                "delta": P[13]})
    
    model.set_solver(ode(model, 0, init, 40, max_step=.5))
    
    plane = []
    time = []
    for step,phase in enumerate(model.states):
        plane.append(phase)
        time.append(model.current_time)
        
    return plane, time   
massres=np.array([9.54470384, 9.73397208, 9.52643002, 9.82767245, 0.30024714, 0.30238171,
 0.34095153, 0.30061384, 0.35568385, 0.37627726, 4.89862284, 5.51998738,
 2.72942349, 3.48481068])

P,T = eval_eco_4d(massres)
P = np.array(P)

fig = plt.figure(num=1, figsize=(12, 12), dpi=150)

ax01 = fig.add_subplot(2, 3, 1)
ax02 = fig.add_subplot(2, 3, 2)
ax03 = fig.add_subplot(2, 3, 3)
ax04 = fig.add_subplot(2, 3, 4)
ax05 = fig.add_subplot(2, 3, 5)
ax06 = fig.add_subplot(2, 3, 6)
ax01.plot(P[:,0],P[:,1])
ax02.plot(P[:,0],P[:,2])
ax03.plot(P[:,0],P[:,3])
ax04.plot(P[:,1],P[:,2])
ax05.plot(P[:,1],P[:,3])
ax06.plot(P[:,2],P[:,3])
plt.show()

fig = plt.figure(1)
ax = fig.add_axes([0, 0, 1, 1], projection='3d')
ax.axis('on')
  
plt.plot(P[:,0],P[:,1])
plt.plot(P[:,0],P[:,2])
plt.plot(P[:,0],P[:,3])
plt.plot(P[:,1],P[:,2])
plt.plot(P[:,1],P[:,3])
plt.plot(P[:,2],P[:,3])
plt.show()

Рассмотрим различные способы изображения векторных полей направлений.
import matplotlib.pyplot as plt
import numpy as np

#создание трехмерного графика
ax = plt.figure().add_subplot(projection='3d')

#определение параметров
X = np.arange(-0.8, 1.0, 0.2)
Y = np.arange(-0.8, 1.0, 0.2)
Z = np.arange(-0.8, 1.0, 0.8)
x1, x2, x3 = np.meshgrid(X,Y,Z)
x4=28.7
a1,a2,a3,a4,p11,p22,p33,p44,p13,p31,beta,gamma,epsilon, delta=9.54470384, 9.73397208, 9.52643002, 9.82767245, 0.30024714, 0.30238171,0.34095153, 0.30061384, 0.35568385, 0.37627726, 4.89862284, 5.51998738,2.72942349, 3.48481068
dx1=a1*x1-p11*x1**2-p13*x1*x3+beta*x2-gamma*x1
dx2=a2*x2-p22*x2**2+gamma*x1-beta*x2
dx3=a3*x3-p33*x3**2-p31*x1*x3+epsilon*x4-delta*x3

#построение поля направлений
ax.quiver(x1, x2, x3, dx1, dx2, dx3, length=0.2, normalize=True)
plt.show()
fig,ax2 = plt.subplots()
x3=12.6
q1,q2 = np.meshgrid(X,Y)
dx11=a1*q1-p11*q1**2-p13*q1*x3+beta*q2-gamma*q1
dx22=a2*q2-p22*q2**2+gamma*q1-beta*q2
ax2.streamplot(q1, q2, dx11,dx22,color='green')

plt.xlabel('x1')
plt.ylabel('x2')

plt.grid()
plt.show()

fig,ax2 = plt.subplots()
x2=29
x4=28.7
q1,q3 = np.meshgrid(X,Y)
dx11=a1*q1-p11*q1**2-p13*q1*q3+beta*x2-gamma*q1
dx33=a3*q3-p33*q3**2-p31*q1*q3+epsilon*x4-delta*q3
ax2.streamplot(q1, q3, dx11,dx33,color='purple')

plt.xlabel('x1')
plt.ylabel('x3')

plt.grid()
plt.show()

Изобразим семейство фазовых кривых на плоскости и в пространстве.
from sympy import *
import numpy as np
import matplotlib.pyplot as plt
#Model 2-2
a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta = symbols("a1 a2 a3 a4 p11 p22 p33 p44 p13 p31 beta gamma epsilon delta", positive = True)
x1, x2, x3, x4 = symbols("x1 x2 x3 x4")
dx1=a1*x1-p11*x1**2-p13*x1*x3+beta*x2-gamma*x1
dx2=a2*x2-p22*x2**2+gamma*x1-beta*x2
dx3=a3*x3-p33*x3**2-p31*x1*x3+epsilon*x4-delta*x3
dx4=a4*x4-p44*x4**2+delta*x3-epsilon*x4  

fx1 = lambdify([x1, x2, x3, a1, p11, p13, beta, gamma], dx1)
fx2 = lambdify([x1, x2, a2, p22, beta, gamma], dx2)
fx3 = lambdify([x1, x3, x4, a3, p33, p31, epsilon, delta], dx3)
fx4 = lambdify([x3, x4, a4, p44, epsilon, delta], dx4)
def dsdt(s, t, a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta):
    x1, x2, x3, x4 = s
    return [fx1(x1, x2, x3, a1, p11, p13, beta, gamma), fx2(x1, x2, a2, p22, beta, gamma), \
            fx3(x1, x3, x4, a3, p33, p31, epsilon, delta), fx4(x3, x4, a4, p44, epsilon, delta)]

def dsdt123(s, t, a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta):
    x1, x2, x3 = s
    x4=0
    return [fx1(x1, x2, x3, a1, p11, p13, beta, gamma), fx2(x1, x2, a2, p22, beta, gamma), \
            fx3(x1, x3, x4, a3, p33, p31, epsilon, delta)]
from scipy.integrate import odeint
par = (9.54470384, 9.73397208, 9.52643002, 9.82767245, 0.30024714, 0.30238171, \
 0.34095153, 0.30061384, 0.35568385, 0.37627726, 4.89862284, 5.51998738,  2.72942349, 3.48481068)
T = np.linspace(0, 3, 1000)
dsol = odeint(dsdt, y0 = [0.5,0.5,1,0.7],t = T, args = par)

fig, ax = plt.subplots(figsize = (6, 6))
for xx in range(1,4):
    for yy in range(1,4):
        for zz in range(1,4):
            dsol3 = odeint(dsdt123, y0 = [xx, yy, zz], t = T, args = par)
            ax.plot(dsol3[:, 0], dsol3[:, 1], "darkblue", lw = 1)

plt.show()

fig, ax = plt.subplots(figsize = (6, 6))
for xx in range(1,4):
    for yy in range(1,4):
        for zz in range(1,4):
            dsol3 = odeint(dsdt123, y0 = [xx, yy, zz], t = T, args = par)
            ax.plot(dsol3[:, 1], dsol3[:, 2], "darkblue", lw = 1)

plt.show()

fig = plt.figure(figsize=(12, 12))
ax = fig.add_subplot(2, 2, 1, projection='3d')
ax.axis('on')
  
t = np.linspace(0, 50, 250)
for xx in range(1,4):
    for yy in range(1,4):
        for zz in range(1,4):
            dsol3 = odeint(dsdt123, y0 = [xx, yy, zz], t = t, args = par)
            ax.plot(dsol3[:,0],dsol3[:,2], "brown", lw = 1)
plt.show()

Вид, когда проекция фазового портрета представляет собой устойчивый узел.
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt

plt.rcParams ['figure.figsize'] = [7, 7]
def ode12(y, t,a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta):
  
    x1, x2=y
    x3=0
    x4=0
    dx1=a1*x1-p11*x1**2-p13*x1*x3+beta*x2-gamma*x1
    dx2=a2*x2-p22*x2**2+gamma*x1-beta*x2
    dx3=a3*x3-p33*x3**2-p31*x1*x3+epsilon*x4-delta*x3
    dx4=a4*x4-p44*x4**2+delta*x3-epsilon*x4
    dydt=[dx1, dx2]
    return dydt
def calcODE(args, y0, dy0, ts = 100, nt = 101):
    y0 = [y0, dy0]
    t = np.linspace(0, ts, nt)
    sol = odeint(ode12, y0, t, args)
    return sol
  
def drawPhasePortrait(args, deltaX = 1, deltaDX = 1, startX = 0,  stopX = 5, startDX = 0, stopDX = 5, ts = 100, nt = 101):
    for y0 in range(startX, stopX, deltaX):
            for dy0 in range(startDX, stopDX, deltaDX):
                sol = calcODE(args, y0, dy0, ts, nt)
                plt.plot(sol[:, 0], sol[:, 1], 'b')
    
    plt.xlabel('x1')
    plt.ylabel('x2')

    plt.grid()
    plt.show()    
      
a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta=1.02493465e+00,  2.47847356e+00,  2.81372429e+00,  3.63661926e+00, \
  1.35823350e-01,  5.80889819e-01,  5.95353589e-01,  5.77255844e-01, \
  2.06452778e-01,  2.07302687e-01,  8.41201821e-01,  7.92649583e-02, 2.47668890e+00, -2.42471155e-03
args=(a1,a2,a3,a4,p11,p22, p33, p44, p13,p31,beta,gamma,epsilon, delta)
drawPhasePortrait(args)

А.5. Стохастизация моделей с помощью аддитивных и мультипликативных гауссовых шумов.
Построение системы СДУ с добавлением гауссова шума в правую часть. Решение с помощью библиотеки sdeint.
import numpy as np
import sdeint
import matplotlib.pyplot as plt
tspan = np.linspace(0.0, 10, 1000)
x0 = np.array([0.5, 0.5,1,0.7])
# Параметры системы по критерию I  
a1, a2, a3, a4 = 9.54470384, 9.73397208, 9.52643002, 9.82767245
p11, p22, p33, p44 = 0.30024714, 0.30238171, 0.34095153, 0.30061384
p13, p31 = 0.35568385, 0.37627726
beta, gamma, epsilon, delta = 4.89862284, 5.51998738, 2.72942349, 3.48481068
def f(x, t):        
        
        A=np.array([a1*x[0] + beta*x[1] - gamma*x[0] - p11*x[0]**2 - p13*x[0]*x[2],
        a2*x[1] - beta*x[1] + gamma*x[0] - p22*x[1]**2,
        a3*x[2] - delta*x[2] + epsilon*x[3] - p31*x[0]*x[2] - p33*x[2]**2,
        a4*x[3] + delta*x[2] - epsilon*x[3] - p44*x[3]**2], float)
        
        return A

def v(x,t):
    V=np.eye(4)
    return V
   
result = sdeint.itoint(f, v, x0, tspan)

plt.plot(tspan, result[:,0], color = 'blue')
plt.plot(tspan, result[:,1], color = 'orange')
plt.plot(tspan, result[:,2], color = 'green')
plt.plot(tspan, result[:,3], color = 'red')
plt.grid()
plt.title('sdeint')
plt.ylabel('x')
plt.xlabel('t')
plt.show()

Стохастизация модели «2 конкурента – 2 ареала миграции» под воздействием шума. Решение методом Эйлера.
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import rcParams
rcParams['font.sans-serif']=['Arial']
rcParams['font.size'] = 14.0
def dydt4(x): #system
    a1, a2, a3, a4 = 9.54470384, 9.73397208, 9.52643002, 9.82767245
    p11, p22, p33, p44 = 0.30024714, 0.30238171, 0.34095153, 0.30061384
    p13, p31 = 0.35568385, 0.37627726
    beta, gamma, epsilon, delta = 4.89862284, 5.51998738, 2.72942349, 3.48481068
    dx = np.zeros(4)
    dx[0]= a1*x[0]-p11*x[0]**2-p13*x[0]*x[2]+beta*x[1]-gamma*x[0]
    dx[1]=a2*x[1]-p22*x[1]**2+gamma*x[0]-beta*x[1]
    dx[2]=a3*x[2]-p33*x[2]**2-p31*x[0]*x[2]+epsilon*x[3]-delta*x[2]
    dx[3]=a4*x[3]-p44*x[3]**2+delta*x[2]-epsilon*x[3]

    return dx
dt = 0.01 #шаг интегрирования
realN = 4
N = round(realN/dt)
t0 = np.linspace(0, realN, N, False) #ряд времени
X = 0.01*np.ones((N,4)) #массив для записи всех значений
for i in range(N-1):
    Ksi = np.zeros(4)
    Ksi[0] = np.random.normal(0.2,1.3)
    Ksi[1] = np.random.normal(0.3,1.3) #стохастическая добавка
    Ksi[2] = np.random.normal(0.3,1.3)
    Ksi[3] = np.random.normal(0.2,1.2)    
    dx = dydt4(X[i])
    X[i+1] = X[i] + dx*dt + Ksi*np.sqrt(dt)
plt.figure()
plt.plot(X[:,0], X[:,1], color = 'black')
plt.grid()
plt.title('Фазовый портрет (стохастическая модель)')
plt.xlabel('X')
plt.ylabel('Y')
plt.show()
plt.plot(t0, X[:,0], color = 'blue')
plt.plot(t0, X[:,1], color = 'orange')
plt.plot(t0, X[:,2], color = 'green')
plt.plot(t0, X[:,3], color = 'red')

t0 = np.linspace(0, realN, N, False) #ряд времени
X = 0.01*np.ones((N,4)) #массив для записи всех значений
for i in range(N-1):    
    dx = dydt4(X[i])
    X[i+1] = X[i] + dx*dt 
plt.plot(t0, X[:,0], linestyle='--', color = 'blue')
plt.plot(t0, X[:,1], linestyle='--',color = 'orange')
plt.plot(t0, X[:,2], linestyle='--',color = 'green')
plt.plot(t0, X[:,3], linestyle='--',color = 'red')

plt.grid()
plt.title('2 конкурента - 2 ареала миграции \nМетод Эйлера \nпод воздействием шума')
plt.ylabel('x')
plt.xlabel('t')
plt.savefig("sde4noise.png")
plt.show()
plt.figure()
plt.plot(X[:,0], X[:,1], color = 'black')
plt.grid()
plt.title('Фазовый портрет (детерминированная модель)')
plt.xlabel('X')
plt.ylabel('Y')
plt.show()

А.6. Сравнительный анализ результатов компьютерных экспериментов.
Сравнение детерминированной модели «жертва – миграция жертвы – хищник – суперхищник» и соответствующих моделей с аддитивным и мультипликативным шумом.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Исходные параметры модели
params = {
    'a1': 20.0000,
    'a2': 20.0000,
    'p11': 4.0000,
    'p22': 2.0000,
    'q13': 0.3000,
    'q14': 0.3000,
    'q34': 0.3766,
    'beta': 0.5000,
    'gamma': 0.1034,
    'c3': 7.7415,
    'p33': 0.1239,
    'c4': 0.1000,
    'p44': 4.8049,
    'd13': 4.3609,
    'd14': 3.0614,
    'd34': 3.7579
}

# Детерминированная модель
def model(y, t, params):
    x1, x2, x3, x4 = y  # 4 фазовые переменные
    
    dx1 = (params['a1'] * x1 
           - params['p11'] * x1**2 
           - params['q13'] * x1*x3 
           - params['q14'] * x1 * x4 
           + params['beta'] * x2 
           - params['gamma'] * x1)
    
    dx2 = (params['a2'] * x2 
           - params['p22'] * x2**2 
           + params['gamma'] * x1 
           - params['beta'] * x2)
    
    dx3 = (-params['c3'] * x3 
           - params['p33'] * x3**2 
           - params['q34'] * x3 * x4 
           + params['d13'] * x1 * x3)
    
    dx4 = (-params['c4'] * x4 
           - params['p44'] * x4**2 
           + params['d14'] * x1 * x4 
           + params['d34'] * x3 * x4)
    
    return [dx1, dx2, dx3, dx4]

# Стохастическая модель с аддитивным шумом
def stochastic_model_additive(y, t, params, noise_additive):
    x1, x2, x3, x4 = y
    
    # Детерминированная часть
    dx1, dx2, dx3, dx4 = model(y, t, params)
    
    # Аддитивный шум
    dx1 += noise_additive * np.random.normal(0, 1)
    dx2 += noise_additive * np.random.normal(0, 1)
    dx3 += noise_additive * np.random.normal(0, 1)
    dx4 += noise_additive * np.random.normal(0, 1)    
    return [dx1, dx2, dx3, dx4]

# Стохастическая модель с мультипликативным шумом
def stochastic_model_multiplicative(y, t, params, noise_multiplicative):
    x1, x2, x3, x4 = y
    
    # Детерминированная часть
    dx1, dx2, dx3, dx4 = model(y, t, params)
    
    # Мультипликативный шум
    dx1 += noise_multiplicative * x1 * np.random.normal(0, 1)
    dx2 += noise_multiplicative * x2 * np.random.normal(0, 1)
    dx3 += noise_multiplicative * x3 * np.random.normal(0, 1)
    dx4 += noise_multiplicative * x4 * np.random.normal(0, 1)    
    return [dx1, dx2, dx3, dx4]

# Решение системы с использованием solve_ivp (детерминированная модель)
def solve_system(y0, t_span, params):
    def system(t, y):
        return model(y, t, params)
    
    sol = solve_ivp(system, t_span, y0, method='BDF', t_eval=np.linspace(t_span[0], t_span[1], 1000))
    return sol.y.T  # Возвращаем траектории в виде массива (N, 4)

# Решение стохастической системы (метод Эйлера-Маруямы)
def solve_stochastic_system(y0, t_span, params, noise, dt=0.01, stochastic_model=None):
    t = np.arange(t_span[0], t_span[1], dt)
    y = np.zeros((len(t), 4))
    y[0] = y0
    
    for i in range(1, len(t)):
        y[i] = y[i-1] + np.array(stochastic_model(y[i-1], t[i-1], params, noise)) * dt    
    return t, y

# Начальные условия
y0 = [1.0, 1.0, 1.0, 1.5]
t_span = (0, 0.5)

# Решение детерминированной системы
solution_det = solve_system(y0, t_span, params)

# Решение стохастической системы с аддитивным шумом
noise_additive = 0.5  # Уровень аддитивного шума
t_stoch_add, solution_stoch_add = solve_stochastic_system(y0, t_span, params, noise_additive, stochastic_model=stochastic_model_additive)

# Решение стохастической системы с мультипликативным шумом
noise_multiplicative = 0.5  # Уровень мультипликативного шума
t_stoch_mult, solution_stoch_mult = solve_stochastic_system(y0, t_span, params, noise_multiplicative, stochastic_model=stochastic_model_multiplicative)

# Визуализация
plt.figure(figsize=(15, 10))
labels = ['Жертва', 'Миграция жертвы', 'Хищник', 'Суперхищник']
colors = ['blue', 'orange', 'green', 'red']

# Графики для детерминированной и стохастических моделей
for i in range(4):
    plt.plot(np.linspace(t_span[0], t_span[1], 1000), solution_det[:, i], color=colors[i], label=f'{labels[i]} (детерминированная)')
    plt.plot(t_stoch_add, solution_stoch_add[:, i], '--', color=colors[i], label=f'{labels[i]} (аддитивный шум)')
    plt.plot(t_stoch_mult, solution_stoch_mult[:, i], ':', color=colors[i], label=f'{labels[i]} (мультипликативный шум)')

plt.xlabel('Время')
plt.ylabel('Популяция')
plt.legend()
plt.grid()
plt.title('Сравнение детерминированной модели и моделей с аддитивным и мультипликативным шумом')
plt.tight_layout()
plt.show()

# Фазовые портреты
plt.figure(figsize=(15, 10))
plt.subplot(2, 2, 1)
plt.plot(solution_det[:, 0], solution_det[:, 1], color='black', label='Deterministic')
#plt.plot(solution_stoch_add[:, 0], solution_stoch_add[:, 1], '--', color='black', label='Additive noise')
#plt.plot(solution_stoch_mult[:, 0], solution_stoch_mult[:, 1], ':', color='black', label='Multiplicative noise')
plt.xlabel('$x_1$ prey')
plt.ylabel('$x_2$ migration')
plt.legend()
plt.grid()

plt.subplot(2, 2, 2)
plt.plot(solution_det[:, 0], solution_det[:, 2], color='orange', label='Детерминированная')
#plt.plot(solution_stoch_add[:, 1], solution_stoch_add[:, 2], '--', color='orange', label='Аддитивный шум')
#plt.plot(solution_stoch_mult[:, 1], solution_stoch_mult[:, 2], ':', color='orange', label='Мультипликативный шум')
plt.xlabel('жертва')
plt.ylabel('Хищник')
plt.legend()
plt.grid()

plt.subplot(2, 2, 3)
plt.plot(solution_det[:, 2], solution_det[:, 3], color='green', label='Детерминированная')
#plt.plot(solution_stoch_add[:, 2], solution_stoch_add[:, 3], '--', color='green', label='Аддитивный шум')
#plt.plot(solution_stoch_mult[:, 2], solution_stoch_mult[:, 3], ':', color='green', label='Мультипликативный шум')
plt.xlabel('Хищник')
plt.ylabel('Суперхищник')
plt.legend()
plt.grid()

plt.subplot(2, 2, 4)
plt.plot(solution_det[:, 0], solution_det[:, 3], color='black', label='Deterministic')
#plt.plot(solution_stoch_add[:, 0], solution_stoch_add[:, 3], '--', color='black', label='Additive noise')
#plt.plot(solution_stoch_mult[:, 0], solution_stoch_mult[:, 3], ':', color='black', label='Multiplicative noise')
plt.xlabel('$x_1$ prey')
plt.ylabel('$x_4$ superpredator')
plt.legend()
plt.grid()

plt.tight_layout()
plt.show()

Модель «два конкурента – один ареал миграции». Сравнительный анализ соответствующих стохастических моделей: с аддитивным шумом, с мультипликативным шумом, добавлением случайных шумов в коэффициенты миграции, двойная стохастизация (случайный шум в коэффициентах миграции и добавление гауссова шума в правые части уравнений).
import numpy as np
import matplotlib.pyplot as plt

# Исходные параметры для первой модели
params = {
    'a1': 10.01260638, 'a2': 10.88500547, 'a3': 10.93361517,'p11':  0.35896471, 'p22':  0.10026308,
    'p33': 0.10092843, 'p13': 0.10291428, 'p31': 0.18355975, 'beta': 3.83926229, 'gamma': 9.13279251         
}
         
# Детерминированная модель
def deterministic_model(y, t, params):
    x1, x2, x3 = y
    
    # Ограничиваем значения переменных
    x1 = max(x1, 0)
    x2 = max(x2, 0)
    x3 = max(x3, 0)   
    
    dx1 = params['a1'] * x1 - params['p11'] * x1**2 - params['p13'] * x1 * x3   + params['beta'] * x2 - params['gamma'] * x1
    dx2 = params['a2'] * x2 - params['p22'] * x2**2 + params['gamma'] * x1   - params['beta'] * x2
    dx3 = params['a3'] * x3 - params['p33'] * x3**2 - params['p31'] * x1 * x3
    return [dx1, dx2, dx3]

# Стохастическая модель с аддитивным шумом
def stochastic_additive(y, t, params):
    deterministic = deterministic_model(y, t, params)
    noise = np.random.normal(0.1, 1.1, size=len(y))  # Аддитивный шум
    return [d + n for d, n in zip(deterministic, noise)]

# Стохастическая модель с мультипликативным шумом
def stochastic_multiplicative(y, t, params):
    deterministic = deterministic_model(y, t, params)
    noise = np.random.normal(0.1, 1.1, size=len(y))  # Мультипликативный шум
    return [d + n * y[i] for i, (d, n) in enumerate(zip(deterministic, noise))]

# Стохастическая модель с шумом для beta и gamma
def stochastic_beta_gamma(y, t, params):
    x1, x2, x3 = y
    
    # Ограничиваем значения переменных
    x1 = max(x1, 0)
    x2 = max(x2, 0)
    x3 = max(x3, 0)
        
    # Добавляем шум к параметрам beta и gamma
    beta_noise = params['beta'] * (0.5 * np.random.normal())  # Мультипликативный шум
    gamma_noise = params['gamma'] * (0.5 * np.random.normal())  # Мультипликативный шум
    
    dx1 = params['a1'] * x1 - params['p11'] * x1**2 - params['p13'] * x1 * x3   + beta_noise * x2 - gamma_noise * x1
    dx2 = params['a2'] * x2 - params['p22'] * x2**2 + gamma_noise * x1 - beta_noise * x2
    dx3 = params['a3'] * x3 - params['p33'] * x3**2 - params['p31'] * x1 * x3
    
    return [dx1, dx2, dx3]

# Стохастическая модель с шумом для beta и gamma additive
def stochastic_beta_gamma_add(y, t, params):
    x1, x2, x3 = y
    
    # Ограничиваем значения переменных
    x1 = max(x1, 0)
    x2 = max(x2, 0)
    x3 = max(x3, 0)
        
    # Добавляем шум к параметрам beta и gamma
    beta_noise = params['beta'] * (0.5 * np.random.normal())  # Мультипликативный шум
    gamma_noise = params['gamma'] * (0.5 * np.random.normal())  # Мультипликативный шум
    dx1 = params['a1'] * x1 - params['p11'] * x1**2 - params['p13'] * x1 * x3   + beta_noise * x2 - gamma_noise * x1 +0.1 * np.random.normal()
    dx2 = params['a2'] * x2 - params['p22'] * x2**2 + gamma_noise * x1 - beta_noise * x2+0.1 * np.random.normal()
    dx3 = params['a3'] * x3 - params['p33'] * x3**2 - params['p31'] * x1 * x3+0.1 * np.random.normal()
    
    
    return [dx1, dx2, dx3]
# Численное решение (метод Эйлера-Маруямы)
import numpy as np

def solve_sde(model, y0, t, params):
    y = np.zeros((len(t), len(y0)))
    y[0] = y0
    # Массив флагов для каждого столбца: True, если в столбце уже было отрицательное значение
    zero_columns = np.zeros(len(y0), dtype=bool)
    
    for i in range(1, len(t)):
        dt = t[i] - t[i-1]
        y[i] = y[i-1] + np.array(model(y[i-1], t[i-1], params)) * dt
        
        # Определяем, какие столбцы имеют отрицательные элементы на текущем шаге
        negative_mask = y[i] < 0
        
        # Обновляем флаги: если столбец стал отрицательным или уже был помечен
        zero_columns = zero_columns | negative_mask
        
        # Обнуляем все столбцы, где zero_columns == True
        y[i][zero_columns] = 0
    
    return y

# Время моделирования
t = np.linspace(0, 20, 1000)  # Уменьшаем шаг времени

# Начальные условия
y0 = [0.5, 0.5, 1.0]  # Начальные значения для x1, x2, x3

# Решение систем
det_solution = solve_sde(deterministic_model, y0, t, params)
additive_solution = solve_sde(stochastic_additive, y0, t, params)
multiplicative_solution = solve_sde(stochastic_multiplicative, y0, t, params)
beta_gamma_solution = solve_sde(stochastic_beta_gamma, y0, t, params)
beta_gamma_add_solution = solve_sde(stochastic_beta_gamma_add, y0, t, params)

# Визуализация траекторий по каждой координате отдельно
variables = ['x1', 'x2', 'x3']
colors = ['darkblue', 'purple', 'blue', 'black','red']
linestyles = ['-', '--', '-.', ':','-']

plt.figure(figsize=(14, 10))

for i, var in enumerate(variables):
    plt.subplot(2, 2, i+1)  # 2 строки, 2 столбца
    plt.plot(t, det_solution[:, i], label='Детерминированная', linestyle=linestyles[0], linewidth=2, color=colors[0])
    plt.plot(t, additive_solution[:, i], label='Аддитивный шум', linestyle=linestyles[1], linewidth=2, color=colors[1])
    plt.plot(t, multiplicative_solution[:, i], label='Мультипликативный шум', linestyle=linestyles[2], linewidth=2, color=colors[2])
    plt.plot(t, beta_gamma_solution[:, i], label='Шум для beta/gamma', linestyle=linestyles[3], linewidth=1, color=colors[3])
    plt.plot(t, beta_gamma_add_solution[:, i], label='Шум для beta/gamma add', linestyle=linestyles[4], linewidth=1, color=colors[4])
    plt.title(f'Траектории для {var}')
    plt.xlabel('Время')
    plt.ylabel(f'Значение {var}')
    plt.legend()
    plt.grid(True)

plt.tight_layout()
plt.show()
for i in range (3):
    print(det_solution[-1,i])


