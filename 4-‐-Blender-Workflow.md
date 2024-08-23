# Configuração Blender
<img align="right" src="https://github.com/user-attachments/assets/9cb6a704-1c6b-43f8-8322-30a6b26d00a7">



Ao utilizar o Blender, é necessário fazer uma configuração na escala métrica do projeto para que ela seja compatível com a escala utilizada na Unreal Engine. Siga as intruções abaixo para configurar o projeto, Ou utilize o projeto Template como modelo inicial para seu projeto de modelagem 3D disponível no [Google Drive](https://drive.google.com/drive/folders/1gY1r6lJN1Xj4Cu9CjfBBu8u8OHgpcKpV?usp=drive_link).
<br /><br />

* Navegue até a aba **Scene**;
* Busque por **Units**;
* Marque a opção **Metric** em **Unit System**;
* Defina a **Unit Scale** em **0.01**;
* Defina o **Length** em **Centimeters**.
<br /><br />

Caso seja necessário, aumente o valor do **End Clipping** da viewport na aba **View** como apresentado na imagem abaixo:

![image](https://github.com/user-attachments/assets/298e1ba6-d5b6-492e-b81f-9895fb2a536d)



<br /><br />
**OBS:** É recomendado a utilização do projeto Template disponível no Google Drive, pois ele já vem com as devidas configurações, assim como um modelo de personagem que pode ser utilizado como referência de escala.
<br clear="right"/>


# Material Configuration
<img align="right" src="https://github.com/ArtForge-GameStudio/.github/assets/14657360/d16b611a-7eb7-4d6d-b83d-a6c9cf678969">

Como regra básica ao configurar os materiais do Modelo, lembre-se em separar os materiais por tipo de shaders, ou seja, caso tenham diferentes tipos de shader em um mesmo objeto como materiais Opacos, Translucidos, Emissivos e etc... Essas partes devem ser separadas nos respectivos tipos de materiais, cada um com um material separado aplicado a malha. 

Alem disso, pode-se separar os materiais por peças do modelo como Parede, Madeira, Azulejo e etc...
<br clear="right"/>


# UCX Collider
Ao configurar os colisores UCX, deve-se garantir que eles sigam as regras do pipeline de FBX Static Mesh presente na [Documentação da Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine?application_version=5.3).

<img align="right" src="https://github.com/ArtForge-GameStudio/.github/assets/14657360/10f049c2-e495-47e5-88a0-97b9a833bdea">
No geral, garanta que a malha UCX siga as seguintes regras:
<br /><br />

1. Seja composta por uma ou multiplas geometrias simples como: cilindros, cubos ou esferas;
2. tenham toda a suma malha fechada de forma convexa;
3. Cubram toda a area que ela deve servir como colisor do objeto;
4. Seja nomeada com as Seguintes regras de Nomeclatura: UCX_NomeDoObjeto_NumDaShapeUCX.
<br clear="right"/>


# Export Static Mesh
<img align="right" src="https://github.com/user-attachments/assets/d2bb024a-4107-488a-8bd7-31142a4ef883">

Lembre-se que para exportar o modelo em um aarquivo de formato FBX, o pivot do modelo deve estar sempre posicionado no centro do mundo e a orientação do modelo deve estar correta, seguindo a orientação do próprio World Space do Blender. Siga as seguintes instruções para exportação:
<br /><br />

1. selecione todo o modelo que deseja exportar, junto com as malhas UCX que o compoem;
2. Navegue até a Aba:  File > Export > FBX;
3. Siga as configurações apresentadas na imagem ao lado como padrão de exportação:  **(Marcações em Amarelo são opcionais)**
4. Nomeio o arquivo FBX com base nas **Regras de Nomenclatura** presente na sessão Regras de Nomenclatura do Wiki.
<br clear="right"/>


# Skeletal Mesh Configuration


# Export Skeletal Mesh

