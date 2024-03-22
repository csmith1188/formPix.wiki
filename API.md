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

### URL
```POST /fill```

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

## Route: Fill with Gradient
This route fills with a gradient starting from a specified position for a specified length.

### URL
```POST /gradient```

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
```POST /setPixel```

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
```POST /setPixels```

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
```POST /say```

### Authentication
Needs api and lights permissions.

### Parameters
| Parameter       | Type                                                          | Default  | Description            |
|-----------------|---------------------------------------------------------------|----------|------------------------|
| text            | String                                                        | Required | The text to display.   |
| textColor       | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required | The color of the text. |
| backgroundColor | [Color](https://github.com/csmith1188/formPix/wiki/API#color) | Required | The background color.  |

### Response
| Status Code | Status                | Description                                                             |
|-------------|-----------------------|-------------------------------------------------------------------------|
| 200         | OK                    | The bar has been filled successfully.                                   |
| 400         | Bad Request           | There's an issue with the provided parameters, it will return an error. |
| 500         | Internal Server Error | There was a error with the server.                                      |