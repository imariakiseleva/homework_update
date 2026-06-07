cook_book = {}

with open('recipes.txt', encoding='utf-8') as file:

    while True:
        dish_name = file.readline().strip()

        if not dish_name:
            break

        ingredient_count = int(file.readline().strip())

        ingredients = []

        for _ in range(ingredient_count):
            ingredient_name, quantity, measure = file.readline().strip().split(' | ')

            ingredients.append({
                'ingredient_name': ingredient_name,
                'quantity': int(quantity),
                'measure': measure
            })

        cook_book[dish_name] = ingredients

        file.readline()

print(cook_book)


def get_shop_list_by_dishes(dishes, person_count):
    dish_list = {}
    for dish in dishes:
        for ingredient in cook_book[dish]:
            name = ingredient['ingredient_name']
            measure = ingredient['measure']
            quantity = ingredient['quantity'] * person_count

            if name in dish_list:
                dish_list[name]['quantity'] += quantity
            else:
                dish_list[name] = {
                    'measure': measure,
                    'quantity': quantity
                }
    return dish_list


files = ['1.txt', '2.txt', '3.txt']

files_data = []

for file_name in files:
    with open(file_name, encoding='utf-8') as file:
        lines = file.readlines()

        files_data.append({
            'file_name': file_name,
            'lines_count': len(lines),
            'lines': lines
        })

files_data.sort(key=lambda file: file['lines_count'])

with open('result.txt', 'w', encoding='utf-8') as result_file:
    for file_data in files_data:
        result_file.write(file_data['file_name'] + '\n')
        result_file.write(str(file_data['lines_count']) + '\n')
        result_file.writelines(file_data['lines'])
        result_file.write('\n')

