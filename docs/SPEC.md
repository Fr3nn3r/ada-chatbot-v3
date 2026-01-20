# AI Chatbot Application Specification

## Project Overview

A fully featured AI chatbot with Python backend and React front-end (shadcn).

## Core Requirements

1. **Model Configuration**: User must be able to configure any of the available models
2. **OpenAI Only**: The app must support only OpenAI
3. **Playground Parameters**: All regular playground parameters must be supported
4. **Advanced Features**: Documents, reasoning, deep research, PRO mode, image generation, websearch, tools - all must be supported assuming it is supported by the Python API
5. **Conversation Storage**: All conversations must be stored for future use and retrieval
6. **Token Display**: The app must display live the number of tokens sent and received by the app to provide a sense of connectiveness to the user
7. **Theming**: The app must support multiple themes and light/dark modes
8. **Dynamic Model List**: The app must be able to list out all the models available dynamically (if available through API) or maintain an updated list of features
9. **Storage Abstraction**: The backend must use file-based storage but the storage layer must use an abstraction so that a DB persistence implementation can be created later
10. **Premium Design**: The development must take particular care to make the app design look and feel premium and professional
11. **Conversation Search**: There must be a search for data from previous conversations
12. **Above and Beyond**: The developers must try to deliver above and beyond the product owner's expectations by adding features that are likely required but not necessarily requested

## Tech Stack

- **Backend**: Python (FastAPI recommended)
- **Frontend**: React with shadcn/ui components
- **AI Provider**: OpenAI API
- **Storage**: File-based with abstraction layer for future DB migration

## Theming Requirements

Apply the theming guidelines from theming-standalone.md:

- 3 color themes (Northern Lights, Default, Pink)
- 3 modes (Light, Dark, System)
- Smooth 500ms circular reveal animations on theme switch
- Automatic system preference detection
- Persistent theme state via localStorage
- Use `@space-man/react-theme-animation` package
- OKLch color space for perceptually uniform colors
- Tailwind CSS with CSS variables
