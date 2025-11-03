# python-lab
# Функція для обчислення z
def obchyslyty_z(x, y):
    if x > 8:
        z = 3 + y
    else:
        z = 9 * x * y
    return z

# Функція для обчислення факторіалу
def factorial(n):
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

# --- Основна частина програми ---
print("=== Завдання 1 ===")
x = float(input("Введіть x: "))
y = float(input("Введіть y: "))
z = obchyslyty_z(x, y)
print("Результат z =", z)

print("\n=== Завдання 2 ===")
n = int(input("Введіть n: "))
print(f"Факторіал числа {n} дорівнює {factorial(n)}")
