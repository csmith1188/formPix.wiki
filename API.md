# Usage in NodeJS
## Set up constants
Set the address for the FormbarJS instance you wish to connect to, and your API Key...
```JS
const FORM_PIX_URL = 'http://172.16.3.100:421/api';
const API_KEY = 'get ur own api key and put it here';
```
You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/apikey`.
## Prepare header for API calls
```JS
let reqOptions =
{
	method: 'POST',
	headers: {
		'API': API_KEY,
		'Content-Type': 'application/json'
	}
};
```

## Add query parameters
You need to use URLSearchParams to convert query parameters into an escaped version the browser can read. For example this turns into "startColor=%23ff0000&endColor=%230000ff"
```JS
let params = new URLSearchParams({
	startColor: '#ff0000',
	endColor: '#0000ff'
}).toString()
```

## Make the GET request
```JS
fetch(`${FORM_PIX_URL}/gradient?${params}`, reqOptions)
	.then((response) => {
		// Convert received data to JSON
		return response.json();
	})
	.then((data) => {
		// Log the data if the request is successful
		console.log(data);
	})
	.catch((err) => {
		// If there's a problem, handle it...
		if (err) console.log('connection closed due to errors:', err);
	});
```

# API

## Request Objects

### Color
this can be in one of three formats
- a hex string ex. ("#aabbcc", "#AABBCC")
- ```JS
  {
    "red": Integer,
    "green": Integer,
    "blue": Integer
  }
  ```
- ```JS
  {
    "r": Integer,
    "g": Integer,
    "b": Integer
  }
  ```

### PixelLocation
this can be in one of two formats
- ```JS
  Integer
  ```
- ```JS
  {
    "x": Integer,
    "y": Integer
  }
  ```

### Pixel
```JS
{
  "pixelNumber": PixelLocation,
  "color": Color
}
```

## Route: Fill with Color
This route fills with a specified color starting from a specified position for a specified length.

## POST Requests

### URL
```POST /api/fill```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter | Type                                                          | Default    | Description                           |
|-----------|---------------------------------------------------------------|------------|---------------------------------------|
| color     | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required   | The color you are setting it to.      |
| start     | Integer                                                       | 0          | Where the section starts.             |
| length    | Integer                                                       | All pixels | How long the section you are fill is. |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |

## Route: Display Progress Bar with Foreground and Background Colors

This route displays a progress bar on the LED strip and optionally animates it based on the provided parameters.

### URL
POST /api/progress

### Authentication
Needs api and lights permissions.

### Parameters

#### Required Parameters
| Parameter | Type  | Default  | Description |
|----------|-------|----------|-------------|
| fg1      | Color | #FFFFFF  | Foreground color 1 (the fill color start). |
| bg1      | Color | #000000  | Background color 1 (the empty bar color start). |

#### Optional Gradient Parameters
| Parameter | Type  | Default | Description |
|----------|-------|---------|-------------|
| fg2      | Color | fg1     | Foreground color 2 (the fill color end). If not provided, a solid color is used. |
| bg2      | Color | bg1     | Background color 2 (the empty bar color end). If not provided, a solid color is used. |

#### Position & Size Parameters
| Parameter | Type    | Default       | Description |
|----------|---------|---------------|-------------|
| start    | Integer | 0             | Starting pixel position on the LED strip. |
| length   | Integer | .env value    | Number of pixels the progress bar spans. |

#### Fill Parameters
| Parameter     | Type    | Default | Description |
|---------------|---------|---------|-------------|
| startingFill  | Integer | 0       | Initial fill percentage (0–100). Allows the bar to start partially filled. |

#### Animation Parameters
| Parameter | Type    | Default | Description |
|----------|---------|---------|-------------|
| duration | Integer | Instant| Animation duration in milliseconds. If omitted, the bar fills instantly to 100%. |
| interval | Integer | 50      | Update interval in milliseconds (lower values are smoother but more CPU intensive). |

### Response
| Status Code | Status                | Description |
|-------------|-----------------------|-------------|
| 200         | OK                    | The progress bar was displayed successfully. |
| 400         | Bad Request           | There was an issue with the provided parameters. |
| 500         | Internal Server Error | An error occurred on the server. |

## Route: Rave mode
This route turns the bar into a mess of colors.

### URL
```POST /api/rave```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter  | Type                                                          | Default    | Description                           |
|------------|---------------------------------------------------------------|------------|---------------------------------------|
| mode       | text                                                          | Required   | The rave you want, it can be rainbow, strobe, pulse, chase, or crazy, which is a combination of all 3 modes      |
| speed      | Integer                                                       | 50         | Animation speed in ms                 |
| intensity  | Integer                                                       | 100        | Brightness level                      |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |

### To stop a rave use the api/rave/stop request.

## Route: Fill with Gradient
This route fills with a gradient starting from a specified position for a specified length.

### URL
```POST /api/gradient```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter  | Type                                                          | Default    | Description                           |
|------------|---------------------------------------------------------------|------------|---------------------------------------|
| startColor | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required   | The start color of the gradient.      |
| endColor   | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required   | The end color of the gradient.        |
| start      | Integer                                                       | 0          | Where the section starts.             |
| length     | Integer                                                       | All pixels | How long the section you are fill is. |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |


## Route: Set Pixel to Color
This route sets a specific pixel on the board with a specified color.

### URL
```POST /api/setPixel```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter | Type                                                                          | Default  | Description                   |
|-----------|-------------------------------------------------------------------------------|----------|-------------------------------|
| Pixel     | [PixelLocation](https://github.com/csmith1188/formPix/wiki/API#pixellocation) | Required | The pixel you are changing.   |
| color     | [Color](https://github.com/csmith1188/formPix/wiki/API#color)                 | Required | The color it is being set to. |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |

## Route: Set Multiple Pixels with Colors
This route sets multiple pixels on the board with specified colors.

### URL
```POST /api/setPixels```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter | Type  | Default  | Description                                                                                                                                                                                                                                                                                                                                                   |
|-----------|-------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pixels    | Array | Required | An array containing the pixel data for an image. Each element in the array represents a pixel and its color information. If there are multiple references to the same pixel, the last one is the one that works. For more details about the structure of the pixel object, refer to the [pixel object](https://github.com/csmith1188/formPix/wiki/API#pixel). |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |

## Route: Display String with Text Color and Background Color
This route displays a string on the board with specified text color and background color.

### URL
```POST /api/say```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter       | Type                                                          | Default  | Description                            |
|-----------------|---------------------------------------------------------------|----------|----------------------------------------|
| text            | String                                                        | Required | The text to display.                   |
| textColor       | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required | The color of the text.                 |
| backgroundColor | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required | The background color.                  |
| scroll          | Integer                                                       | Optional | The speed in ms that the text will scroll across the board.|

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |

## Route: Play Sound

This route plays a sound file on the display board.

### URL
```
POST /api/playSound
```

### Authentication
Requires an `api` header with `auxiliary` permissions.

### Parameters
| Parameter | Type   | Default | Description                                            |
|-----------|--------|---------|--------------------------------------------------------|
| formbar   | String | Null    | The filename of a formbar sound effect to play.        |
| meme      | String | Null    | The filename of a meme sound effect to play.           |
| volume    | Integer| 75      | The volume that you want the sound effect to play.     |

- You can only play one sound at a time. If both `formbar` and `meme` are provided, the request will be rejected.
- You must provide at least one of `formbar` or `meme`.
- If a sound is already playing, the request will be rejected until it finishes.
- Filenames must exactly match those returned by `/api/getSounds`.

### Response
| Status Code | Status                | Description                                                         |
|-------------|-----------------------|---------------------------------------------------------------------|
| 200         | OK                    | The sound is being played.                                          |
| 400         | Bad Request           | There's an issue with the provided parameters.                      |
| 404         | Not Found             | The sound file you are trying to play does not exist.               |
| 429         | Too Many Requests     | Another sound is already playing. Try again when it has finished.   |
| 500         | Internal Server Error | There was an error with the server.                                 |

## GET Requests

### URL
```GET /api/getDisplay```

### Authentication
Needs api permission.

### Parameters
No parameters required.

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | Successfully retrieved the current display information.                 |
| 500         | Internal Server Error | There was an error with the server.                                     |

### Response Body (200 OK)
```json
{
  "source": "Formpix",
  "display": {
    "message": "formbeta.yorktechapps.com",
    "textColor": "#FFFFFF",
    "backgroundColor": "#000000",
    "scroll": 100,
    "textLength": 25,
    "isActive": true,
    "timestamp": "2026-02-26T14:19:53.000Z",
    "brightness": 100,
    "isScrolling": true
  }
}
```

| Field           | Type    | Description                                                              |
|-----------------|---------|--------------------------------------------------------------------------|
| message         | String  | The current text being displayed on the LED board.                       |
| textColor       | String  | The hex color code of the text (e.g., "#FFFFFF" for white).             |
| backgroundColor | String  | The hex color code of the background (e.g., "#000000" for black).       |
| scroll          | Number  | The scroll speed in milliseconds (lower = faster).                       |
| textLength      | Number  | The length of the current message in characters.                         |
| isActive        | Boolean | Whether a custom message is currently being displayed.                   |
| timestamp       | String  | ISO 8601 timestamp of when the display was last updated (null if never).|
| brightness      | Number  | The brightness level of the display (0-100).                             |
| isScrolling     | Boolean | Whether the text is currently scrolling based on message length.         |

### Notes
- If no message has been displayed yet, it returns the default Formbar URL message
- The `isActive` field is `false` when showing the default message, `true` when showing a custom message
- The `isScrolling` field is calculated based on whether the text length exceeds the display width

## Route: Get Sounds

This route returns a list of all available sounds.

### URL
```
GET /api/getSounds
```

### Authentication
Requires an `api` header with `auxiliary` permissions.

### Parameters
| Parameter | Type   | Default | Description                                                                 |
|-----------|--------|---------|-----------------------------------------------------------------------------|
| type      | String | Null    | Filter sounds by type. Accepted values: `formbar`, `meme`. Omit to get all. |

### Response
| Status Code | Status                | Description                                              |
|-------------|-----------------------|----------------------------------------------------------|
| 200         | OK                    | Returns the sound list. See formats below.               |
| 400         | Bad Request           | An invalid `type` value was provided.                    |
| 500         | Internal Server Error | There was an error with the server.                      |