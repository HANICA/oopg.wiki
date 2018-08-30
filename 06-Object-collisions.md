In deze tutorial gaan we kijken naar hoe het werkt als `GameObjects` elkaar raken.

Dit is ietsje makkelijker te verwezenlijken omdat je niet een TileMap nodig hebt om het te maken.

Voor de Collision van een GameObject is er ook een interface die we kunnen implementeren: [`ICollidableWithGameObjects`](http://hanica.github.io/oopg/nl/han/ica/oopg/collision/ICollidableWithGameObjects.html).

We maken allereerst een nieuwe GameObject aan waar de Player tegen aan kan botsen.

Gebruik bijvoorbeeld het volgende plaatje (weer van [Kenney](https://kenney.nl)):

![disc](assets/platformPack_tile011.png)

De stappen hiervoor zijn dus:
    * Een nieuwe class maken die overerft van SpriteObject (die weer overerft van GameObject)
    * SpriteObject een plaatje geven
    * SpriteObject toevoegen aan de GameWorld (zie eerdere tutorials)
    * SpriteObject ICollidableWithGameObjects laten implementeren

Voor deze tutorial is het plaatje toegevoegd aan een `Disc` class die ziet er vrijwel hetzelfde uit als Player zonder de keyboard interactie. We voegen nog iets toe aan de update, zodat we de disc heen en weer zien gaan.

```java
	@Override
	public void update() {
		if (x < 0) {
			setDirectionSpeed(90, speed);
		}   
		if (x> world.getWidth() - this.getWidth()) {
			setDirectionSpeed(270, speed);
		}
	}
```

Nou moeten we deze (of de Player) nog Collidable maken. Voor nu voegen we de collision toe aan de `Disc` class. We implementeren de juiste interface. Dan kan de body van de methode `gameObjectsCollisionOccurred` er zo uitzien:

```java
	@Override
	public void gameObjectCollisionOccurred(List<GameObject> collidedGameObjects) {
		for (GameObject go: collidedGameObjects) {
			if (go instanceof Player) {				
				world.deleteGameObject(this);
			}
		}
	}
```

Als het goed is verdwijnt de `Disc` nu alleen als de speler er tegen aanspringt. Het kan zijn dat het niet *pixel perfect* aanvoelt. Dat kan kloppen. Daar moet je dan nog even wat aanpassingen voor maken.

<video class="video media" id="video-rawvelvetyisabellinewheatear" alt="demo GIF" autoplay="" playsinline="" preload="auto" poster="https://thumbs.gfycat.com/RawVelvetyIsabellinewheatear-poster.jpg" tabindex="-1" width="1020" height="1056"><source src="https://giant.gfycat.com/RawVelvetyIsabellinewheatear.webm" type="video/webm"><source src="https://giant.gfycat.com/RawVelvetyIsabellinewheatear.mp4" type="video/mp4"><source src="https://thumbs.gfycat.com/RawVelvetyIsabellinewheatear-mobile.mp4" type="video/mp4"></video><img alt="" class="tracking-pixel" style="display: none;" src="https://px.gfycat.com/px.gif?gfyid=rawvelvetyisabellinewheatear&amp;context=%2Fgifs%2Fdetail%2Frawvelvetyisabellinewheatear&amp;app_id=com.gfycat.website&amp;utc=a8c63469-6742-409f-9dea-d8236316465b&amp;stc=781cb8a0-d28e-4d68-acd2-7062d934a3d0&amp;cache=1535621116429">