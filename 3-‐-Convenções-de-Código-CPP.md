***
![image](https://github.com/ArtForge-GameStudio/.github/assets/14657360/cd89bddb-69fe-424d-8326-48bc4b31ea4c)
Aqui, delineamos as práticas recomendadas e as regras essenciais para garantir consistência, legibilidade e colaboração eficaz em nossos projetos. Utilizamos algumas convenções na nomenclatura de nossas variáveis, métodos, classes e afins.
***
## Variáveis
- Variáveis do tipo membro de classe:
```cpp 
public:
	// Variáveis do tipo pública deverão seguir a padronização **camelCase**
	int publicVariable;

private:
	// Variáveis do tipo privada deverão seguir a padronização **camelCase** contendo um "_" antes de seu nome.
	float _privateVariable;

protected:
	// Variáveis do tipo protegida deverão seguir a padronização **PascalCase** contendo um "_" antes de seu nome.
	double _ProtectedVariable;



/* - - - - PARTICULARIDADE DAS VARIÁVEIS BOOLEANAS - - - - */
private:
	/* Variáveis do tipo booleanas deverão seguir o mesmo princípio das anteriores de acordo ao 
           encapsulamento, com a adição de um "b" como primeira letra do nome.*/
	bool _bprivateVariable;
```

- Variáveis do tipo atributo ou escopo de Métodos
```cpp

```
