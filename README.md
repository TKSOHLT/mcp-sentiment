# Proyecto MCP - Análisis de Sentimientos
Este proyecto es parte del [curso MCP de Hugging Face](https://huggingface.co/learn/mcp-course).

## **Configuración del proyecto**

Se crea el entorno virtual de python y se instalan las dependencias necesarias:

    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    pip install "gradio[mcp]" textblob

## **Ejecución del servidor**

El servidor inicia ejecutando el siguiente comando:

    aplicación Python.py

## **Probando el servidor**

Hay dos maneras de probar el servidor:

1. **Interfaz web:**

    - Abrir **http://localhost:7860** en el navegador

    - Ingresar algún texto y hacer clic en "Enviar"

    - Se deberá ver los resultados del análisis de sentimientos

2. **Esquema MCP:**

    - Se puede visitar http://localhost:7860/gradio_api/mcp/schema

    - Esto muestra el equema de la herramienta MCP que utilizarán los clientes

    - También, se puede encontrar en **"Usar vía API o MCP"** en la página de aplicación de Gradio
