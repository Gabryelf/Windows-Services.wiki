# Введение в ADO.NET
## Версия кода третьей версии приложения для работы с таблицами SQL Server в Visual Studio 
> Главный метод "Main" - запуск программы - дополнен текстовым интерфейсом!
>
>  Создан класс UserRepository - вся работа с базой данных в отдельном классе
>
> Создан класс User - модель данных
>
> Обновлен Program.cs — теперь этот скрипт становится чистым интерфейсом (UI)
>
> Итог: Вынесена вся работа с базой данных в отдельный класс (Repository), код чистым и может быть использован повторно, подготовлена основа для будущих проектов (Web API, WPF, MVC)


>

```cs
﻿using Microsoft.Data.SqlClient;

namespace AdoNetTrainee
{
    public class UserRepository
    {
        private readonly string _connectionString;

        // Конструктор получает строку подключения
        public UserRepository(string connectionString)
        {
            _connectionString = connectionString;
        }

        // 1. ПОЛУЧИТЬ ВСЕХ ПОЛЬЗОВАТЕЛЕЙ
        public List<User> GetAllUsers()
        {
            List<User> users = new List<User>();

            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "SELECT Id, Name, Age FROM Users ORDER BY Id";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                using (SqlDataReader reader = command.ExecuteReader())
                {
                    while (reader.Read())
                    {
                        users.Add(new User
                        {
                            Id = reader.GetInt32(0),
                            Name = reader.GetString(1),
                            Age = reader.GetInt32(2)
                        });
                    }
                }
            }

            return users;
        }

        public User GetUserByName(string name)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "SELECT Id, Name, Age FROM Users WHERE Name = @Name";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                {
                    command.Parameters.AddWithValue("@Name", name);

                    using (SqlDataReader reader = command.ExecuteReader())
                    {
                        if (reader.Read())
                        {
                            return new User
                            {
                                Id = reader.GetInt32(0),
                                Name = reader.GetString(1),
                                Age = reader.GetInt32(2)
                            };
                        }
                    }
                }
            }

            return null; // Пользователь не найден
        }

        // 2. НАЙТИ ПОЛЬЗОВАТЕЛЯ ПО ID
        public User GetUserById(int id)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "SELECT Id, Name, Age FROM Users WHERE Id = @Id";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                {
                    command.Parameters.AddWithValue("@Id", id);

                    using (SqlDataReader reader = command.ExecuteReader())
                    {
                        if (reader.Read())
                        {
                            return new User
                            {
                                Id = reader.GetInt32(0),
                                Name = reader.GetString(1),
                                Age = reader.GetInt32(2)
                            };
                        }
                    }
                }
            }

            return null; // Пользователь не найден
        }

        // 3. ДОБАВИТЬ ПОЛЬЗОВАТЕЛЯ
        public int AddUser(string name, int age)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "INSERT INTO Users (Name, Age) VALUES (@Name, @Age); SELECT SCOPE_IDENTITY();";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                {
                    command.Parameters.AddWithValue("@Name", name);
                    command.Parameters.AddWithValue("@Age", age);

                    // Возвращает Id добавленной записи
                    return Convert.ToInt32(command.ExecuteScalar());
                }
            }
        }

        // 4. ОБНОВИТЬ ПОЛЬЗОВАТЕЛЯ
        public bool UpdateUser(int id, string name, int age)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "UPDATE Users SET Name = @Name, Age = @Age WHERE Id = @Id";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                {
                    command.Parameters.AddWithValue("@Id", id);
                    command.Parameters.AddWithValue("@Name", name);
                    command.Parameters.AddWithValue("@Age", age);

                    int rowsAffected = command.ExecuteNonQuery();
                    return rowsAffected > 0; // true если обновилось
                }
            }
        }

        // 5. УДАЛИТЬ ПОЛЬЗОВАТЕЛЯ
        public bool DeleteUser(int id)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();
                string sqlQuery = "DELETE FROM Users WHERE Id = @Id";

                using (SqlCommand command = new SqlCommand(sqlQuery, connection))
                {
                    command.Parameters.AddWithValue("@Id", id);

                    int rowsAffected = command.ExecuteNonQuery();
                    return rowsAffected > 0; // true если удалилось
                }
            }
        }
    }
}


```

```cs
﻿namespace AdoNetTrainee
{
    public class User
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public int Age { get; set; }

        public override string ToString()
        {
            return $"Id: {Id}, Имя: {Name}, Возраст: {Age}";
        }
    }
}

```

```cs
﻿using Microsoft.Data.SqlClient;

namespace AdoNetTrainee
{
    internal class Program
    {
        static string connectionString = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=TraineeDB;Integrated Security=True;";
        static UserRepository repository = new UserRepository(connectionString);

        static void Main(string[] args)
        {
            Console.WriteLine("🏢 СИСТЕМА УПРАВЛЕНИЯ ПОЛЬЗОВАТЕЛЯМИ (ADO.NET)");
            Console.WriteLine("===================================================\n");

            bool exit = false;

            while (!exit)
            {
                Console.WriteLine("\nВыберите действие:");
                Console.WriteLine("1 - Показать всех пользователей");
                Console.WriteLine("2 - Добавить нового пользователя");
                Console.WriteLine("3 - Найти пользователя по Id");
                Console.WriteLine("4 - Найти пользователя по Name");
                Console.WriteLine("5 - Обновить пользователя");
                Console.WriteLine("6 - Удалить пользователя по Id");
                Console.WriteLine("7 - Выход");
                Console.Write("\nВаш выбор: ");

                string choice = Console.ReadLine();
                Console.WriteLine();

                switch (choice)
                {
                    case "1":
                        ShowAllUsers();
                        break;

                    case "2":
                        AddNewUser();
                        break;

                    case "3":
                        FindUserById();
                        break;

                    case "4":
                        FindUserByName();
                        break;

                    case "5":
                        UpdateUser();
                        break;

                    case "6":
                        DeleteUser();
                        break;

                    case "7":
                        exit = true;
                        Console.WriteLine("До свидания!");
                        break;

                    default:
                        Console.WriteLine("❌ Неверный выбор. Попробуйте снова.");
                        break;
                }
            }
        }

        static void ShowAllUsers()
        {
            var users = repository.GetAllUsers();

            if (users.Count == 0)
            {
                Console.WriteLine("📭 В базе нет пользователей.");
                return;
            }

            Console.WriteLine("\n📋 СПИСОК ПОЛЬЗОВАТЕЛЕЙ:");
            Console.WriteLine("┌─────┬──────────────┬─────┐");
            Console.WriteLine("│ Id  │ Name         │ Age │");
            Console.WriteLine("├─────┼──────────────┼─────┤");

            foreach (var user in users)
            {
                Console.WriteLine($"│ {user.Id,-3} │ {user.Name,-12} │ {user.Age,3} │");
            }

            Console.WriteLine("└─────┴──────────────┴─────┘");
        }

        static void AddNewUser()
        {
            try
            {
                Console.Write("Введите имя: ");
                string name = Console.ReadLine();

                Console.Write("Введите возраст: ");
                int age = int.Parse(Console.ReadLine());

                int newId = repository.AddUser(name, age);
                Console.WriteLine($"✅ Пользователь добавлен с Id: {newId}");
            }
            catch (FormatException)
            {
                Console.WriteLine("❌ Ошибка: возраст должен быть числом!");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❌ Ошибка: {ex.Message}");
            }
        }

        static void FindUserById()
        {
            try
            {
                Console.Write("Введите Id: ");
                int id = int.Parse(Console.ReadLine());

                var user = repository.GetUserById(id);

                if (user != null)
                {
                    Console.WriteLine($"\n🔍 НАЙДЕН ПОЛЬЗОВАТЕЛЬ:");
                    Console.WriteLine($"Id: {user.Id}");
                    Console.WriteLine($"Имя: {user.Name}");
                    Console.WriteLine($"Возраст: {user.Age}");
                }
                else
                {
                    Console.WriteLine($"\n⚠️ Пользователь с Id={id} не найден.");
                }
            }
            catch (FormatException)
            {
                Console.WriteLine("❌ Ошибка: Id должен быть числом!");
            }
        }

        static void FindUserByName()
        {
            try
            {
                Console.Write("Введите имя (name): ");
                string name = Console.ReadLine();

                var user = repository.GetUserByName(name);

                if (user != null)
                {
                    Console.WriteLine($"\n🔍 НАЙДЕН ПОЛЬЗОВАТЕЛЬ:");
                    Console.WriteLine($"Id: {user.Id}");
                    Console.WriteLine($"Имя: {user.Name}");
                    Console.WriteLine($"Возраст: {user.Age}");
                }
                else
                {
                    Console.WriteLine($"\n⚠️ Пользователь с Name={name} не найден.");
                }
            }
            catch (FormatException)
            {
                Console.WriteLine("❌ Ошибка: некоектное имя!");
            }
        }
        static void UpdateUser()
        {
            try
            {
                Console.Write("Введите Id пользователя для обновления: ");
                int id = int.Parse(Console.ReadLine());

                Console.Write("Введите новое имя: ");
                string name = Console.ReadLine();

                Console.Write("Введите новый возраст: ");
                int age = int.Parse(Console.ReadLine());

                bool updated = repository.UpdateUser(id, name, age);

                if (updated)
                    Console.WriteLine($"✅ Пользователь с Id={id} обновлен!");
                else
                    Console.WriteLine($"⚠️ Пользователь с Id={id} не найден.");
            }
            catch (FormatException)
            {
                Console.WriteLine("❌ Ошибка: введите корректные данные!");
            }
        }

        static void DeleteUser()
        {
            try
            {
                Console.Write("Введите Id для удаления: ");
                int id = int.Parse(Console.ReadLine());

                bool deleted = repository.DeleteUser(id);

                if (deleted)
                    Console.WriteLine($"✅ Пользователь с Id={id} удален!");
                else
                    Console.WriteLine($"⚠️ Пользователь с Id={id} не найден.");
            }
            catch (FormatException)
            {
                Console.WriteLine("❌ Ошибка: Id должен быть числом!");
            }
        }
    }
}

```