
![Peek 2023-06-16 15-55](https://github.com/deanminik/wp-full/assets/43184649/38cb2f4f-2c62-40f7-b4c4-3214444d876a)


```
.formulario-landing-solicitud-prestamo {
    input[type="radio"] {
        padding: 2.1em;
        -webkit-appearance: none;
        outline: 0.1em solid #222222;
        outline-offset: 0.1em;
        border-radius: 8px;
    }

    input[type="radio"]:checked {
        display: inline-block;
        background-color: #001e61;
        outline: none;
    }
    input[type="radio"]:checked::after {
        content: url("/wp-content/themes/betheme/css/info_sobre_prest/images/check.svg");
        position: absolute;
        -webkit-transform: translate(-50%, -50%);
        -ms-transform: translate(-50%, -50%);
        transform: translate(-50%, -50%);
    }
}
```