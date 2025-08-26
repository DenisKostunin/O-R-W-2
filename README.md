def get_shop_list_by_dishes(cook_book, dishes, person_count):
    """
    Создает список покупок для заданных блюд и количества персон.
    
    Args:
        cook_book (dict): Словарь с рецептами
        dishes (list): Список названий блюд
        person_count (int): Количество персон
        
    Returns:
        dict: Словарь с названием ингредиентов и его количества
    """
    shop_list = {}
    
    for dish_name in dishes:
        # Проверяем, есть ли блюдо в кулинарной книге
        if dish_name not in cook_book:
            print(f"Блюдо '{dish_name}' не найдено в cook_book!")
            continue
            
        # Перебираем все ингредиенты блюда
        for ingredient in cook_book[dish_name]:
            name = ingredient['ingredient_name']
            quantity = ingredient['quantity']
            measure = ingredient['measure']
            
            # Вычисляем общее количество ингредиента с учетом количества персон
            total_quantity = quantity * person_count
            
            # Если ингредиент уже есть в списке, суммируем количество
            if name in shop_list:
                # Проверяем, что единицы измерения совпадают
                if shop_list[name]['measure'] == measure:
                    shop_list[name]['quantity'] += total_quantity
                else:
                    # Если единицы измерения разные, сообщаем об ошибке
                    print(f"Внимание: ингредиент '{name}' имеет разные единицы измерения "
                          f"({measure} и {shop_list[name]['measure']}) в разных блюдах!")
                    # Можно выбрать одну из единиц или оставить как есть
                    # В данном случае оставляем первоначальную единицу измерения
                    shop_list[name]['quantity'] += total_quantity
            else:
                # Добавляем новый ингредиент в список
                shop_list[name] = {
                    'measure': measure,
                    'quantity': total_quantity
                }
    
    return shop_list


# Пример использования функции
if __name__ == "__main__":
    # Пример cook_book (должен быть получен из файла)
    cook_book = {
        'Омлет': [
            {'ingredient_name': 'Яйцо', 'quantity': 2, 'measure': 'шт.'},
            {'ingredient_name': 'Молоко', 'quantity': 100, 'measure': 'мл'},
            {'ingredient_name': 'Помидор', 'quantity': 2, 'measure': 'шт'}
        ],
        'Утка по-пекински': [
            {'ingredient_name': 'Утка', 'quantity': 1, 'measure': 'шт'},
            {'ingredient_name': 'Вода', 'quantity': 2, 'measure': 'л'},
            {'ingredient_name': 'Мед', 'quantity': 3, 'measure': 'ст.л'},
            {'ingredient_name': 'Соевый соус', 'quantity': 60, 'measure': 'мл'}
        ],
        'Запеченный картофель': [
            {'ingredient_name': 'Картофель', 'quantity': 1, 'measure': 'кг'},
            {'ingredient_name': 'Чеснок', 'quantity': 3, 'measure': 'зубч'},
            {'ingredient_name': 'Сыр гауда', 'quantity': 100, 'measure': 'г'}
        ]
    }
    
    # Тестируем функцию
    result = get_shop_list_by_dishes(cook_book, ['Запеченный картофель', 'Омлет'], 2)
    
    # Выводим результат
    print("{")
    for ingredient, info in sorted(result.items()):
        print(f"  '{ingredient}': {{'measure': '{info['measure']}', 'quantity': {info['quantity']}}},")
    print("}")