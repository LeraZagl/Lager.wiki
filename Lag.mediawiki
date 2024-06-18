#include <iostream> 

// Функция для инициализации матрицы символами '*'
void initializeMatrix(char** grid, int n, int m) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            grid[i][j] = '*';
        }
    }
}

// Функция для генерации деревьев на поле
void generateTrees(char** grid, int n, int m, int countOfTrees) {
    int count = n * m;
    while (count >= 0) {
        int i_index = rand() % n;
        int j_index = rand() % m;
        if (grid[i_index][j_index] != 'T') {
            grid[i_index][j_index] = 'T';
            countOfTrees--;
        }
        else {
            count++;
        }
        if (countOfTrees == 0) {
            break;
        }
        count--;
    }
}

// Функция для добавления лагерей вокруг деревьев
void addCamps(char** grid, int n, int m) {
    for (int i = 0; i < n; i++) { //перебирет стороки и столбцы в сетке
        for (int j = 0; j < m; j++) {
            if (grid[i][j] == 'T') {
                int count = 0;
                if (i - 1 >= 0) { 
                    if (i - 2 >= 0) {
                        if (grid[i - 2][j] == 'C') {
                            count++;
                        }
                        if (j - 1 >= 0) {
                            if (grid[i - 2][j - 1] == 'C') {
                                count++;
                            }
                        }
                        if (j + 1 < m) {
                            if (grid[i - 2][j + 1] == 'C') {
                                count++;
                            }
                        }
                    }
                    if (j + 1 < m) {
                        if (grid[i - 1][j + 1] == 'C' || grid[i][j + 1] == 'C') {
                            count++;
                        }
                    }
                    if (j - 1 >= 0) {
                        if (grid[i - 1][j - 1] == 'C' || grid[i][j - 1] == 'C') {
                            count++;
                        }
                    }
                    if (count == 0) {
                        grid[i - 1][j] = 'C';
                        j++;
                        if (j == m) {
                            break;
                        }
                    }
                }
            }
            if (grid[i][j] == 'T') {
                int count = 0;
                if (j + 1 < m) {
                    if (j + 2 < m) {
                        if (grid[i][j + 2] == 'C') {
                            count++;
                        }
                        if (i - 1 >= 0) {
                            if (grid[i - 1][j + 2] == 'C') {
                                count++;
                            }
                        }
                        if (i + 1 < n) {
                            if (grid[i + 1][j + 2] == 'C') {
                                count++;
                            }
                        }
                    }
                    if (i - 1 >= 0) {
                        if (grid[i - 1][j + 1] == 'C' || grid[i - 1][j] == 'C') {
                            count++;
                        }
                    }
                    if (i + 1 < n) {
                        if (grid[i + 1][j + 1] == 'C' || grid[i + 1][j] == 'C') {
                            count++;
                        }
                    }
                    if (count == 0) {
                        grid[i][j + 1] = 'C';
                        j++;
                        if (j == m) {
                            break;
                        }
                    }
                }
            }
            if (grid[i][j] == 'T') {
                int count = 0;
                if (i + 1 < n) {
                    if (i + 2 < n) {
                        if (grid[i + 2][j] == 'C') {
                            count++;
                        }
                        if (j - 1 >= 0) {
                            if (grid[i + 2][j - 1] == 'C') {
                                count++;
                            }
                        }
                        if (j + 1 < m) {
                            if (grid[i + 2][j + 1] == 'C') {
                                count++;
                            }
                        }
                    }
                    if (j - 1 >= 0) {
                        if (grid[i + 1][j - 1] == 'C' || grid[i][j - 1] == 'C') {
                            count++;
                        }
                    }
                    if (j + 1 < m) {
                        if (grid[i + 1][j + 1] == 'C' || grid[i][j + 1] == 'C') {
                            count++;
                        }
                    }
                    if (count == 0) {
                        grid[i + 1][j] = 'C';
                        j++;
                        if (j == m) {
                            break;
                        }
                    }
                }
            }
            if (grid[i][j] == 'T') {
                int count = 0;
                if (j - 1 >= 0) {
                    if (j - 2 >= 0) {
                        if (grid[i][j - 2] == 'C') {
                            count++;
                        }
                        if (i - 1 >= 0) {
                            if (grid[i - 1][j - 2] == 'C') {
                                count++;
                            }
                        }
                        if (i + 1 < n) {
                            if (grid[i + 1][j - 2] == 'C') {
                                count++;
                            }
                        }
                    }
                    if (i - 1 >= 0) {
                        if (grid[i - 1][j - 1] == 'C' || grid[i - 1][j] == 'C') {
                            count++;
                        }
                    }
                    if (i + 1 < n) {
                        if (grid[i + 1][j - 1] == 'C' || grid[i + 1][j] == 'C') {
                            count++;
                        }
                    }
                    if (count == 0) {
                        grid[i][j - 1] = 'C';
                        j++;
                        if (j == m) {
                            break;
                        }
                    }
                }
            }
        }
    }
}

// Функция для вывода матрицы на экран
void printMatrix(char** grid, int n, int m) {
    int count = 0;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) { 
            if (grid[j][i] == 'C') {
                count++;
            }
        }
        std::cout << "  " << count; // выводим полученое значение
        count = 0;
    }
    std::cout << "\n";
    for (int i = 0; i < m; i++) { // переход на следущие строчку, и разделение
        std::cout << "---";
    }
    std::cout << "\n";
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            std::cout << "  " << grid[i][j];
        }
        for (int j = 0; j < m; j++) {
            if (grid[i][j] == 'C') {
                count++;
            }
        }
        std::cout << " | " << count;
        count = 0;
        std::cout << "\n\n";
    }
}

int main() {
    setlocale(LC_ALL, "rus");
    srand(time(0));
    int n, m, countOfTrees;
    std::cout << "Введите высоту поля: ";
    std::cin >> n;
    std::cout << "Введите ширину поля: ";
    std::cin >> m;
    std::cout << "Введите количество деревьев, которые хотите расположить внутри поля: ";
    std::cin >> countOfTrees;
    std::cout << "\nОбозначения:\n* - свободная клетка\nT - клетка, на которой находится дерево\nC - клетка, на которой находится лагерь\n\n";
    char** grid = new char* [n];
    for (int i = 0; i < n; i++) {
        grid[i] = new char[m];
    }
    while (true)
    {
        initializeMatrix(grid, n, m);
        generateTrees(grid, n, m, countOfTrees);
        addCamps(grid, n, m);
        int countT = 0, countC = 0;
        for (int i = 0; i < n; i++)
            for (int j = 0; j < m; j++)
            {
                if (grid[i][j] == 'T')
                    countT++;
                if (grid[i][j] == 'C')
                    countC++;
            }
        if (countT == countOfTrees && countC == countOfTrees)
            break;
    }
    printMatrix(grid, n, m);
    for (int i = 0; i < n; i++) {
        delete[] grid[i];
    }
    delete[] grid;
    return 0;
}
