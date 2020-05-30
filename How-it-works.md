### Запуск приложения
Давайте посмотрим что происходит когда вы запускаете консольное приложение с clforms. Ниже приведён пример описания точки входа в программу
```C#
/// <summary>
/// Class of entry point
/// </summary>
class Program
{
    /// <summary>
    /// Entry point of App
    /// </summary>
    private static void Main(string[] args)
        => AppLoader.CreateDefaultBuilder(args)
            .UseStartup<Startup>()
            .Build()
            .Start(new MainWindow());
}
```
Всё начинается с загрузчика приложения. Его задача подготовить всё необходимое для работы. `AppLoader` создаёт загрузчик приложения по умолчанию, реализующий `IAppBuilder` вызывая метод `CreateDefaultBuilder` с аргументами запуска консольного приложения. Эти аргументы, вы можете получить в момент выполнения программы, обратившись к глобальному объекту `Application`.
```C#
var args = Application.StartupParameters;
```
`IAppBuilder` также предоставляет доступ к `Microsoft.Extensions.DependencyInjection.IServiceCollection`где вы можете specifies the contract of service descriptors посредством вызова метода `ConfigureServices`. Однако, кажется самым удобным способом регистрации собственных сервисов было бы отдельное место. Для этих целей существует `AppBuilderExtensions` который регистрирует любой пользовательский класс. реализующий `IStartup`. Именно это мы и наблюдаем сразу после вызова метода `CreateDefaultBuilder`
```C#
…
.UseStartup<Startup>()
…
```
Its represents platform specific configuration that will be applied to a `IAppBuilder` when building an `IApp`. This class should be inherit from `IStartup` interface. Use `ConfigureServices` method for configure **IoC** of application. In runtime you can get specified instances like this:
```C#
using Microsoft.Extensions.DependencyInjection
var service = Application.ServiceProvider.GetService<instance_type>();
```
Also you can override core implementations of any types like `ISystemColors`, `IEventLoop`, `IPseudographicsProvider`, `IControlLifeCycle`, `IEnvironment` and `IApp`.
The `Configure` method allow set additional properties of added instances. For example, if you want to set `OutputEncoding` of `IPseudographicsProvider` but haven't own implemented, do like this:
```C#
provider.SetConfigure<IPseudographicsProvider>(configure =>
{
    configure.OutputEncoding = Encoding.GetEncoding("Utf-8");
});
```
Look at the `Startup` file example below
```C#
/// <inheritdoc cref="IStartup"/>
public class Startup : IStartup
{
    /// <inheritdoc cref="IStartup.ConfigureServices"/>
    public void ConfigureServices(IServiceCollection services)
    {
        // Optional
        // Called by the application to configure the app's services.
    }

    /// <inheritdoc cref="IStartup.Configure"/>
    public void Configure(IServiceProvider provider)
    {
        provider.SetConfigure<IPseudographicsProvider>(configure =>
        {
            configure.OutputEncoding = Encoding.GetEncoding("Utf-8");
        });
    }
}
```
После подготовки всех необходимых сервисов для будущей работы, выполняется построение приложения и окончательная сборка всех зависимостей для запуска жизненного цикла.
```C#
.Build()
```
В этот момент инициализируется collection of service descriptors и регистрируются все пользовательские сервисы.
> Если вы не переопределяли системные классы, реализующие интерфейсы из списка ниже, то осуществляется регистрация их default implementation
> * ISystemColors (*Color of a Windows display element*)
> * IEventLoop (*Event queue processing*)
> * IPseudographicsProvider (*Represents the standard input, output, and error streams for pseudographics interface*)
> * IControlLifeCycle (*Represents the life cycle of controls*)
> * IEnvironment (*Provides information about, and means to manipulate, the current environment and platform*)
> * IApp (*Represents a configured application*)  

После этого выполняется метод `Configure` из указанного ранее `Startup` класса где осуществляется вся подготовительная работа с ранее зарегистрированными сервисами.  
В завершении вызывается метод `Start` с единственным параметром типа `Window`, который инициализирует главное окно приложения и запускает жизненный цикл, пока пользователь не закрое главное окно
```C#
.Start(new MainWindow());
```