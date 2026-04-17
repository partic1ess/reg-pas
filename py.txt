lis = {
    "nurel": "123"
}
def reg():
    print("\n ---Регистрация---")
    username = input("Введите логин: ").strip()
    password = input("Введите пароль: ").strip()
    
    if not username or not password:
        print("Ошибка, логин или пароль не могут быть пустыми!")
        return
    
    if username in lis:
        print("Ошибка, такой пользователь уже существует!")
        return
    
    lis[username] = password
    print("Регистрация прошла успешна!")    
    
def sing_in():
    print("\n ---Вход---")
    username = input("Введите логин: ").strip()
    password = input("Введите пароль: ").strip()
    
    if not username or not password:
        print("Ошибка, логин или пароль не могут быть пустыми!")
        return
    
    if username in lis and lis[username] == password:
        print(f"Добро пожаловать, {username}, доступ разрешен!")
    else:
        print("Ошибка, логин или пароль не верные!")

def main_sc():
    while True:
        print("\n1.Регистрация")
        print("2.Вход")
        print("3.Выход")
        
        choise_fun = input("Выберите цифру с (1-3):")
        
        if choise_fun == "1":
            reg()
        elif choise_fun == "2":
            sing_in()
        elif choise_fun == "3":
            print("Программа заверщена.")
            break
        else:
            print("Неверный выбор, попробуйте снова.")
            
if name == "__main__":
    main_sc()
