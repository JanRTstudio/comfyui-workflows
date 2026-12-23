# All the prompts

Every prompt behind the pictures in the video, exactly as we ran them. "Image 1", "image 2" and so on are the reference pictures, in the order you connect them. To use a prompt, change the clothes, the prop and the light to your own.

## 1. A scene in words (Ideogram 4.6)

Workflow: `scene_in_words.json`, set up with the night train. Images 1-3 are her three photos: front, three-quarter, full body. Magic Prompt on, 12 steps, seed 1. For another scene, paste the part before "Keep her face" into box 1 (box 2 stays).

### Red ribbon

```text
Fashion editorial portrait photograph, Christmas story. Waist-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) sits against a giant glossy red-lacquered gift box, a wide red silk-satin ribbon from the box looping loosely around her bare shoulders like a stole. She wears a black velvet strapless dress and small gold drop earrings, chin slightly lowered, eyes up into the lens. Background: seamless deep crimson. Light: crisp sculpting light from high on the left, satin highlights on the ribbon, a soft shadow falling behind her. 85mm lens at f/5.6, rich red-on-red palette. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

### First snow

```text
Fashion editorial portrait photograph, Christmas story, outdoors at blue hour. Chest-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) wears a cream shearling coat with the hood resting back on her shoulders and raises one hand in a white knit glove close to her lips, a single snowflake resting on the fingertip, her gaze on the lens. Large soft snowflakes fall around her, sharp in front and glowing behind. Background: a dark pine forest melting into deep blue bokeh. Light: warm amber light from the right on her face against the cold blue dusk. 105mm lens at f/2. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

### Ice rink

```text
Fashion editorial portrait photograph, Christmas story, night. Waist-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) stands at the edge of an outdoor ice rink, a pair of white vintage figure skates hanging by their laces over one shoulder. She wears a pale-blue angora sweater and white mittens, looking softly into the lens. Background: string lights over the rink dissolve into large round gold bokeh against a deep navy night. Light: warm soft light from the left like a lantern, cool ambient fill. 85mm lens at f/1.8. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

### Gold star

```text
Fashion editorial portrait photograph, Christmas story. Waist-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) holds a large glowing gold Christmas-tree star against her chest in both hands, its warm light rising onto her face and catching in her eyes. She wears an emerald-green velvet dress with a small white collar. Background: deep darkness with the soft out-of-focus glow of a tall Christmas tree behind her. Light: the star is the main light, warm from below, with a faint cool rim light on her hair from behind. 85mm lens at f/2, rich emerald and gold. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

### Night train

```text
Cinematic fashion editorial photograph, Christmas story. Waist-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) sits by the window of a vintage night-train dining car, holding a champagne coupe, half turned to the camera. She wears a tailored burgundy velvet tuxedo jacket with satin lapels over a black silk top, and small diamond studs. Polished walnut paneling, one brass table lamp with a pleated shade; through the window, snowy mountain pines under a deep blue night sky. Light: the warm brass lamp beside her is the only key light, lighting one side of her face in amber, cool blue moonlight from the window as a thin edge light on her hair and shoulder. 35mm lens, low-key, cinematic. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

### Angel

```text
Fantasy fashion editorial portrait photograph, Christmas story. Waist-up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) stands with huge sculpted white-feather angel wings rising behind her shoulders, the feathers tipped in gold leaf. She wears an ivory silk draped gown with a high draped neckline, and a thin hammered-gold halo crown. Behind her head a warm glowing ring of light backlights stray strands of hair and the edges of the feathers. Background: deep warm darkness with a few floating golden dust motes. Light: soft gold-toned light from the front left, the glowing ring as backlight. She looks straight into the lens. 105mm lens at f/2.8. Keep her face exactly as in the reference: the same facial features, face shape, eyes, nose, lips, skin tone, hair color, hair length and hairstyle; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm, composed expression with closed lips. Clean, uncluttered set with only the one key prop. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

The Klein pictures in this part use the same prompts and photos, with its tags: `<ref_image_0>` for image 1, `<ref_image_1>` for image 2. Qwen 2.1 got only her front photo, so its prompts say "the woman in `<image1>`".

## 2. The fitting room (FLUX 3 Klein)

Images 1-3 are her photos, image 4 is the dress photo.

### The live demo (`fitting_room.json`)

The three prompt boxes in the workflow, joined.

**1. Who she is**

```text
The woman in image 1, image 2 and image 3 is one person: front, three-quarter and full-body photos. Keep her exactly: the same face, eyes, nose, lips, hair color, hair length and hairstyle, body, and her own skin tone on her face, neck, shoulders, arms and hands. Do not beautify, slim, lighten or de-age her. She is the only person in the picture.
```

**2. What to take from the dress photo**

```text
She wears only the outfit that the other woman models in image 4, exactly as shown there: the same garment, cut, neckline, color, fabric, pattern and trim. Her own clothes from image 1, image 2 and image 3 are gone: no T-shirt under it, just her bare skin wherever the outfit leaves skin bare. Take only the clothes from image 4, nothing of that woman: not her face, hair, skin tone, shoes or background.
```

**3. The scene: snow**

```text
Luxury fashion editorial photograph, Christmas story, at blue hour in a snowy birch forest. Three-quarter length from the knees up. She stands still among the white trunks, one hand resting lightly on a birch, her gaze direct, calm expression with closed lips. Heavy snow is falling; flakes close to the lens are sharp and glow like stars. Light: warm amber light from the right on her face and the dress, against the deep cool blue of dusk. 50mm lens at f/2.8, medium-format film look, real skin texture, sharp eyes, fine film grain. No text or logos.
```

**3. The scene: candles**

```text
Luxury fashion editorial photograph, Christmas story. Three-quarter length from the knees up. She stands beside a gilded Baroque chair, one hand on its carved back, with a calm, regal expression and closed lips. Set: an oxblood lacquered wall, a tall brass candelabra with lit tapered candles beside her. Soft light falls on her from high on the left, out of the picture, with deep falloff into rich shadow; the only light sources in view are the candle flames. Medium-format camera, 110mm lens at f/4, rich jewel tones, real skin texture, sharp eyes, fine film grain. No text or logos.
```

### The other fitting room pictures

These ran in the official template, **FLUX 3 Image Klein Distilled: Image Edit**, with its prompt upsampler on. There the pictures are tagged `<ref_image_0>`, `<ref_image_1>` and so on, starting at 0. The upsampler rewrites your prompt with a second model, so your result will differ more from ours.

**Red velvet dress, snowy birch forest**

```text
Luxury fashion editorial photograph, Christmas story, at blue hour in a snowy birch forest. Three-quarter length from the knees up. The woman shown in <ref_image_0>, <ref_image_1> and <ref_image_2> (one person: front, three-quarter and full-body photos) wears the outfit that the other woman models in <ref_image_3>, exactly as shown there: the same garment, cut, color, fabric, pattern and trim. Take only the clothes from <ref_image_3>, nothing of that woman: not her face, hair, skin tone, shoes or background. She stands still among the white trunks, one hand resting lightly on a birch, her gaze direct. Heavy snow is falling; flakes close to the lens are sharp and glow like stars. Light: warm amber light from the right on her face and the dress, against the deep cool blue of dusk. 50mm lens at f/2.8, medium-format film look. Her face, hair and body come from <ref_image_0>: the same facial features, face shape, eyes, nose, lips, hair color, hair length and hairstyle, and her own skin tone on her face, neck, shoulders, arms and hands; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm expression with closed lips. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

**Knit sweater dress, by the fire**

```text
Intimate fashion editorial photograph, Christmas story, quiet luxury. Three-quarter length from the knees up. The woman shown in <ref_image_0>, <ref_image_1> and <ref_image_2> (one person: front, three-quarter and full-body photos) wears the outfit that the other woman models in <ref_image_3>, exactly as shown there: the same garment, cut, color, fabric, pattern and trim. Take only the clothes from <ref_image_3>, nothing of that woman: not her face, hair, skin tone, shoes or background. She stands beside a large stone fireplace in a dark mountain chalet, one hand resting on the mantel, looking into the camera. Behind her, a tall undecorated fir tree with a few beeswax candles and a window with falling snow in blue evening light. Light: the fire is the key light, low and warm from the left, the window behind glows cool blue. 85mm lens at f/1.8, low-key. Her face, hair and body come from <ref_image_0>: the same facial features, face shape, eyes, nose, lips, hair color, hair length and hairstyle, and her own skin tone on her face, neck, shoulders, arms and hands; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm expression with closed lips. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

**Tartan gown, candles**

```text
Luxury fashion editorial photograph, Christmas story. Three-quarter length from the knees up. The woman shown in <ref_image_0>, <ref_image_1> and <ref_image_2> (one person: front, three-quarter and full-body photos) wears the outfit that the other woman models in <ref_image_3>, exactly as shown there: the same garment, cut, color, fabric, pattern and trim. Take only the clothes from <ref_image_3>, nothing of that woman: not her face, hair, skin tone, shoes or background. She stands beside a gilded Baroque chair, one hand on its carved back, with a calm, regal expression. Set: an oxblood lacquered wall, a tall brass candelabra with lit tapered candles beside her. Light: one large soft light high on the left, deep falloff into rich shadow, the candle flames adding warm points of light. Medium-format camera, 110mm lens at f/4, rich jewel tones. Her face, hair and body come from <ref_image_0>: the same facial features, face shape, eyes, nose, lips, hair color, hair length and hairstyle, and her own skin tone on her face, neck, shoulders, arms and hands; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm expression with closed lips. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

**No model in the shop photo (Ideogram 4.6 here)**

```text
Luxury fashion editorial photograph, Christmas story. Three-quarter length from the knees up. The woman shown in image 1, image 2 and image 3 (one person: front, three-quarter and full-body photos) wears the outfit from image 4, exactly as shown there: the same garment, cut, color, fabric, pattern and trim. She stands beside a gilded Baroque chair, one hand on its carved back, with a calm, regal expression. Set: an oxblood lacquered wall, a tall brass candelabra with lit tapered candles beside her. Light: one large soft light high on the left, deep falloff into rich shadow, the candle flames adding warm points of light. Medium-format camera, 110mm lens at f/4, rich jewel tones. Her face, hair and body come from image 1: the same facial features, face shape, eyes, nose, lips, hair color, hair length and hairstyle, and her own skin tone on her face, neck, shoulders, arms and hands; do not beautify, slim, lighten or de-age her. She is the only person in the picture. Calm expression with closed lips. Real photograph, real skin texture with no retouching, sharp eyes, fine film grain. No text, titles or logos anywhere in the picture.
```

## 3. A photo you love (Qwen Image 2.1)

Workflow: `photo_you_love.json`. No prompt enhancer, 25 steps, seed 1. Image 1 is the photo you love, image 2 is her front photo. Keep the `<image1>` and `<image2>` tags.

### With the skin line (use this one)

```text
Replace the woman in <image1> with the woman in <image2>. Change her whole body to match <image2>: her face, her hair, and the skin tone of her neck, shoulders, chest, arms and hands, so her skin is the same color everywhere. Keep the pose, the outfit, the camera framing, the lighting and everything else in <image1> unchanged; relight her to match the scene. Do not beautify, slim, lighten or darken her beyond the reference. Real photograph, natural skin texture.
```

### The first try, without it

Her T-shirt came along with this one.

```text
Replace the woman in <image1> with the young woman in <image2>. Keep the pose, the outfit, the camera framing, the lighting and everything else in <image1> unchanged; relight her face to match the scene. Her face must be exactly the reference: the same facial features, face shape, eyes, nose, lips, skin tone and hairstyle; do not beautify, slim, lighten or de-age her. Real photograph, natural skin texture.
```

## The three photos of her

Both women are generated. Juggernaut MOSS drew the three angles in one picture, and we cut it into three.

```text
A professional photograph made of three photos side by side on one plain light-gray background, all three showing the same woman: a 24-year-old Chinese woman with light warm skin, straight glossy black hair cut in a sleek chin-length bob with a side part, dark-brown eyes and soft natural brows. She wears a plain white crew-neck t-shirt and light-blue straight jeans. In the left photo she faces the camera straight on, chest up, eyes looking into the camera with a relaxed, neutral expression. In the middle photo she is seen from head to shoulders with her head turned about 45 degrees to her right, a three-quarter view. In the right photo she stands full length from head to toe with her arms relaxed by her sides. Soft diffused daylight from a large window on the left, gentle soft shadows. The color palette is muted, with true-to-life skin tones. Shot at eye level with an 85mm lens, sharp focus on her face, natural skin texture with fine vellus hair and a subtle natural sheen, little or no makeup. The image has a clean, natural look like an ordinary reference photo.
```
