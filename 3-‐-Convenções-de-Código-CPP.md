***
![image](https://github.com/ArtForge-GameStudio/.github/assets/14657360/cd89bddb-69fe-424d-8326-48bc4b31ea4c)
Aqui, delineamos as práticas recomendadas e as regras essenciais para garantir consistência, legibilidade e colaboração eficaz em nossos projetos. Utilizamos algumas convenções na nomenclatura de nossas variáveis, métodos, classes e afins.
***
## Regras de Nomenclatura
- Variáveis do tipo membro de classe:
```cpp 
public:
	// Variáveis do tipo pública deverão seguir a padronização "camelCase"
	int publicVariable;

private:
	// Variáveis do tipo privada deverão seguir a padronização "camelCase" contendo um "_" antes do nome.
	float _privateVariable;

protected:
	// Variáveis do tipo protegida deverão seguir a padronização "PascalCase" contendo um "_" antes do nome.
	double _ProtectedVariable;



/* - - - - PARTICULARIDADE DAS VARIÁVEIS BOOLEANAS - - - - */
private:
	/* Variáveis do tipo booleanas deverão seguir o mesmo princípio das anteriores de acordo ao 
           encapsulamento, com a adição de um "b" como primeira letra do nome.*/
	bool _bprivateBoolVariable;

protected:
        bool _bProtectedBoolVariable;
```


- Variáveis do tipo atributo ou escopo de Métodos:
```cpp
// Variáveis do tipo atributo de métodos deverão seguir a padronização "PascalCase"
void MyClass::MyFirstMethod(int ParamVariable)
{
	int MethodVariable;  // Variáveis de escopo de métodos devem seguir a padronização "PascalCase"
}
```


- Classes:
```cpp
/* O nome das classes deve ser igual ao do arquivo CPP no projeto "Lembrando que a prórpia Unreal 
adiciona letras ao início do nome utilizadas para identificação como o 'A' que é identificador para 
classes do tipo Actor", contendo a TAG_ referente ao tipo de classe e seguindo a padronização "PascalCase" */
UCLASS()
class MODULENAME_API ACD_MyActorClass: public AActor
{
	GENERATED_BODY()

        ACD_MyActorClass();

        void MethodExemple(int Parameter); // Nome de métodos deve seguir a padronização "PascalCase"
};
```


- Interfaces:
```cpp
// O nome de interfaces deve seguir a padronização "PascalCase"
class IICD_InterfaceExemple
{
        GENERATED_BODY()

public:
        void InterfaceMethods();
};
```


- Structs:
```cpp
// O nome das Structs deve seguir a padronização "PascalCase"
USTRUCT()
struct FSCD_StructName
{
        GENERATED_BODY()
};
```


- Namespaces:
```cpp
/* O nome das namespace devem seguir a padronização "SNAKE_CASE" tendo todas as letras em caixa alta */
namespace MY_NAMESPACE
{
    // Função ou Classes no namespace seguem a padronização "PascalCase" 
    void MinhaFuncao();
}
```
***

## Estruturação de Classes:
Segue abaixo um exemplo da estruturação de código de classes do projeto.
```cpp
UCLASS()
class SEUPROJETO_API ACD_MyActorClass : public AActor
{
	GENERATED_BODY() // A Macro de Linker deve ser o primeiro elemento da classe

/* Após a macro, deve seguir todas as variáveis da classe seguindo a ordem de encapsulamento 
   public, private e protected. Os encapsulamentos devem ter separação entre si por 1 linha de 
   espaço, com seus elementos sem separação entre eles. */
public: 
	UPROPERTY(EditAnywhere, BlueprintReadWrite)
	int publicVariable1;
        UPROPERTY(EditAnywhere, BlueprintReadWrite)
	int publicVariable2;

private:
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly)
	FString _privateVariable;

protected:
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
	float _ProtectedVariable1;
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
	float _ProtectedVariable2;
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
	float _ProtectedVariable3;


/* Após as variáveis, segue o grupo de métodos da classe que devem ser separados das variáveis por 2 linhas
   seguindo a ordem de encapsulamento public, private e protected. Cada grupamento de encapsulamento deve ser 
   separado por 1 linha de espaço, com os membros sem espaçamento entre si. */
public:
        /* Métodos Construtores e Reservados deverão ser os primeiros métodos a aparecer e devem ser separados
           dos demais grupos. */
	ACD_MyActorClass();
        virtual void BeginPlay() override;
        virtual void Tick(float DeltaTime) override;


/* Demais métodos devem ser separados dos métodos especiais por 2 linhas. */
public:
        /* Métodos do tipo Setters, Getters ou inline devem ser os primeiros da lista e devem seguir a 
           ordem Setters, Getters e inline */
	UFUNCTION(BlueprintCallable)
	void SetHPValue(int Parameter);
        UFUNCTION(BlueprintCallable)
        int GetHPValue();
        inline int Multiply(int ValueX, int ValueY) const;
        inline float Subtract(float ValueX, float ValueY) const;

        // Demais métodos devem ser separados dos Setters e Getters por 1 linha.
	UFUNCTION(BlueprintCallable)
	void MethodExemple1(int Parameter);
	UFUNCTION(BlueprintCallable)
	bool MethodExemple2(bool bParameter);

private:
       UFUNCTION(BlueprintCallable)
       void MethodExemple3(int Parameter);
};

/* Implementação de métodos do tipo inline devem ser feitas no próprio arquivo de cabeçalho abaixo da 
classe com 1 linha de espaçamento, e não devem ter espaçamento entre si. */
inline int ACD_MyActorClass::Multiply(int ValueX, int ValueY) const
{ return ValueX * ValueY; }
inline float ACD_MyActorClass::Subtract(float ValueX, float ValueY) const
{ return ValueX - ValueY; }
```
***