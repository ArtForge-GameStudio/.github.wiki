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
	bool _bprivateVariable;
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
***

## Estruturação de Classes:

