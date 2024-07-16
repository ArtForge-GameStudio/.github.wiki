# Import Static Mesh
<img align="right" src="https://github.com/user-attachments/assets/a9712186-74cf-4f70-934b-1d4380313aa0">
Ao importar o arquivo FBX siga as instruções apresentadas abaixo para importação:
<br /><br />

1. Adicione as pastas respectivas para a static mesh que será importada, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Importe a mesh e siga as configurações de importação apresentadas na imagen ao lado;
3. Importe as texturas da static mesh e configure-as corretamente.
4. Crie instancias de materiais baseados nos materiais padrões do projeto de acordo ao seu tipo de shading, nomeie-os seguindo as Regras de Nomenclatura apresentadas no Wiki e configure-os no editor de arquivos FBX.
<br clear="right"/>
<br /><br />

# Import Textures
Ao importar os mapas das texturas siga as instruções apresemtadas abaixo para importação:

**OBS:** O ChannelPack Map deve ser configurado seguindo a seguinte ordem de mapas em seus respectivos canais RGB: `MRAO` (Metallic, Roughness, Ambient Occlusion)
<br /><br />

1. Adicione as pastas respectivas para a textura que será importada, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Importe as texturas e siga as configurações de arquivo apresentadas abaixo:
* **Configuração de texturas por tipo:**
  * **Albedo Map:** 
    * **Texture Group:** Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Default (DXT1/5, BC1/3 on DX11)`.
    * **sRGB:** `Enable`.
    * **Filter:** `Default (from Texture Group)`.

  * **Normal Map:**
    * **Texture Group:** Selecione um grupo de acordo com o tipo de objeto: `WorldNormalMap, CharacterNormalMap, WeaponNormalMap, VehicleNormalMap`.
    * **Compression Settings:** `Normalmap (DXT5, BC5 on DX11)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Default (from Texture Group)`.

  * **ChannelPack Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Default (DXT1/5, BC1/3 on DX11)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Tri-linear`.

  * **Height Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Grayscale (G8/16, RGB8 sRGB)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Tri-linear`.

  * **Mask Map:**
    * **Texture Group**: Selecione um grupo de acordo com o tipo de objeto: `World, Character, Weapon, Vehicle, Effects, UI`.
    * **Compression Settings:** `Mask (no sRGB)` ou `Grayscale (G8/16, RGB8 sRGB)`.
    * **sRGB:** `Disable`.
    * **Filter:** `Default (from Texture Group)` or `Tri-linear`.
<br /><br />

# Material Configuration
Para adicionar materiais aos modelos 3D, siga as instruções apresentadas abaixo:
<br /><br />

1. Adicione as pastas respectivas para os materiais que serão adicionados, lembre-se de seguir a estrutura de diretórios apresentada no Wiki;
2. Crie Instâncias dos materiais bases do projeto que se encontram na pasta `Content/VFX/Shaders/Materials/Assets`.
3. Nomeie-os seguindo as Regras de Nomenclatura apresentadas no Wiki e configure-os no editor de arquivos FBX.
4. Mova as Instâncias criadas para as respectivas pastas adicionadas.
5. Configure o Material Instance.
6. Adicione o material ao modelo 3D através do editor de arquivos FBX.


# LOD Configuration


# Import Skeletal Mesh


# Skeletal Mesh Configuration


# Level Instance
Assista ao seguinte vídeo sobre o uso do Level Instance:
[![Video Thumbnail](https://github.com/user-attachments/assets/0ab05384-bfe5-4cf1-ac67-092229f2cec1)](https://youtu.be/MOIXPN_IUkw)

Procedimentos para uso nos projetos:
1. Crie o PREFAB do Level Instance
2. Defina o nome do prefab seguindo as Regras de Nomenclatura presentes no Wiki
3. Salve na pasta respectiva seguindo a Estrutura de Diretórios presente no Wiki
