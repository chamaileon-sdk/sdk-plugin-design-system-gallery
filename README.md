# sdk-plugin-design-system-gallery

Design System Gallery is a collection of APIs that provide access to various design system elements, such as icons. Currently, it only includes icons APIs. The icons are a collection of SVG-based icons from Material Design Icons, Open Peeps, and Humaaans, that can be rendered as PNG images. The APIs allow developers to easily integrate these design elements into their applications, ensuring consistency and adherence to design guidelines.

## Icons APIs
The Icons APIs provide endpoints to fetch and render various SVG-based icons as PNG images. It supports Material Design Icons, Open Peeps, and Humaaans icon sets.

Each route dynamically generates and serves the requested icon with customizable style, size, and color parameters. Each request returns a PNG image buffer and each change creates a new response and a new image buffer.

### API Endpoints
Currently, the icons APIs consist of 5 different endpoints:

Single icon endpoints:
- `/mdiIcons/:iconStyle/:iconName/:iconSize/:iconColor.png`
- `/openPeepsIcons/:iconStyle/:iconName/:iconSize/:iconColor.png`
- `/humaaans/:iconStyle/:iconName/:iconSize/:iconColor.png`

Batch icon endpoints:
- `/openPeepsIcons/svgs`
- `/humaaans/svgs`

For single icon API endpoints, the parameters are as follows:
- `iconStyle`: The style of the icon (e.g., 'filled', 'outlined', 'rounded', 'two-tone', 'sharp' for Material Design Icons).
- `iconName`: The specific name of the icon to fetch.
- `iconSize`: The desired size of the icon in pixels.
- `iconColor`: The color of the icon in HEX format (without the # prefix). 

For Open Peeps endpoints when the iconStyle is "monochromatic" and for Humaans endpoints, the iconColor parameter is ignored as the APIs currently does not support color customization for those.

OpenPeeps and Humaans batch endpoints can be used to display all available icons on the application, where the received SVGs can be rendered on the client side.
For batch endpoints, you can send a GET request to the endpoints and they will return with an array of icon svg objects.

Material Design Icons on the other hand, can be displayed on the client side by the usage of Google Fonts CDN:
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Material+Icons|Material+Icons+Outlined|Material+Icons+Two+Tone|Material+Icons+Round|Material+Icons+Sharp"/>
```

### Example API

Request for single icon endpoints:
```js
GET ${externalElementsBackendBaseUrl}/mdiIcons/filled/home/64/FF5733.png
```

Single icon endpoint responds with a PNG image.

Request for batch icon endpoints:
```js
GET ${externalElementsBackendBaseUrl}/openPeepsIcons/svgs
GET ${externalElementsBackendBaseUrl}/humaaans/svgs
```

Response of openPeeps batch end point:
```js
{
	"monochromatic": [
		{
			"name": "open-peeps-1",
			"content": "<svg ...><...></svg>"
		},
		{
			"name": "open-peeps-2",
			"content": "<svg ...>...</svg>"
		}
	],
	"multicolor": [
		{
			"name": "open-peeps-3",
			"content": "<svg ...>...</svg>"
		},
		{
			"name": "open-peeps-4",
			"content": "<svg ...>...</svg>"
		}
	]
}
```

Response of humaaans batch end point:
```js
[
	{
		"name": "humaaans-1",
		"content": "<svg ...><...></svg>"
	},
	{
		"name": "humaaans-2",
		"content": "<svg ...>...</svg>"
	}
]
```

### Working Example
For working example of Icons APIs, you can use the provided Docker image.

The most recent docker image that can be used to test the APIs locally;

```bash
docker pull ghcr.io/chamaileon-sdk/sdk-plugin-design-system-gallery:latest
```

```bash
docker run -d -p 12004:12004 ghcr.io/chamaileon-sdk/sdk-plugin-design-system-gallery:latest
```

Then you can access the API on: [http://localhost:12004/example](http://localhost:12004/example)

### Example Usage
A similar API is used for [**SDK Playground**](https://sdk-playground.chamaileon.io/) to render icons as png in the email editor. In the playground, a user is provided with icons list to select from and then after selection, the image element is updated with the API endpoint as the src attribute.

Example API call on SDK Playground:
```js
// Direct API call example:
GET `${externalElementsBackendBaseUrl}/mdiIcons/filled/3k_plus/343/%231762C5.png`
```

More info about API usage can be found [**here.**](https://chamaileon.io/sdk/v2/docs/email-editor/#icons-apis)

Screenshot of an example Icons API usage on SDK Playground:

<img src="./assets/image.png" width="300" />
