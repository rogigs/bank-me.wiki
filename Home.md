# Frontend

## Brainstorming and Prototyping

- UI design

![image](https://github.com/rogigs/bank-me/assets/49894949/e9ea691c-2b79-4402-916d-7bd28e038d1d)

- Route definition
  - Authentication
    - /[entities]/registrar
    - /[entities]/multiplos-registros
    - /[entities]/editar
    - /[entities]/deletar
    - /[entities]/ver-mais
   - No Authentication
     - /
     - /criar-conta
- Design System 
  - The colors are based on the logo of a fictitious company
  - The font is widely used in modern financial projects
- Architecture
  - SSR
  - Layers
  - Atomic design

## Web Performance

**Scenario:** In the first path "/, the Logo Image is the Largest Contentful Paint(CLS) at screen. So, we need put attribute fetchPriority to do the image loading faster could.

_S1:_ No cache provided by server NextJS

| Without fetchPriority                                                                                                 | With fetchPriority                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ![Captura de tela 2025-01-08 223848](https://github.com/user-attachments/assets/75fd4a4e-bfd1-413e-a2c9-1d20348af84e) | ![Captura de tela 2025-01-08 223951](https://github.com/user-attachments/assets/9735423d-8c23-4ba9-8541-6a5fd5f98293) |

_S2:_ Cache provided by server NextJS

| Without fetchPriority                                                                                                 | With fetchPriority                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ![Captura de tela 2025-01-08 223951](https://github.com/user-attachments/assets/24f92a71-f926-461c-abb5-77bdaea6b920) | ![Captura de tela 2025-01-08 224401](https://github.com/user-attachments/assets/b143b006-481b-4727-92c1-3067a6f95961) |

**Scenario**: Pre load next route in pagination to improve UX

![image](https://github.com/user-attachments/assets/119cb38a-39ba-4e8f-a8e0-6c26dd7e26ae)

**Scenario**: Cache pages that have been visited to enhance UX and avoid unnecessary fetches

![image](https://github.com/user-attachments/assets/e7ca0000-e5a5-43d0-9435-0396b59aa2fc)

## Accessibility

* Definition of language

` <html lang="pt-br">`

_Caption: Code of frontend/src/app/layout.tsx_

Because of that, ARIA messages and routes are in Portuguese (pt-BR).

* Semantic HTML and ARIA

![image](https://github.com/user-attachments/assets/081d8e7f-fff9-4983-be82-5b2966010b70)
_Caption: Code of the IntroductionLogin component that is used on the login page_

### Forms

* Ensuring that users recognize errors by using descriptive colors and names (useful for assistive technology)

![Captura de tela 2025-01-08 232748](https://github.com/user-attachments/assets/d6eba898-fdde-4258-9d98-98115465ba33)

* Keyboard Accessibility - page elements are interactive with the keyboard

https://github.com/user-attachments/assets/4183419e-6a7c-46b3-92df-6ddbe8b2c696

* Semantic HTML, autocomplete and ARIA

| FormLogin                                                                                 | FormField                                                                                 | FormFieldError                                                                            |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| ![image](https://github.com/user-attachments/assets/b8a9b0dd-bd9b-4d6d-bcef-f4183108abc3) | ![image](https://github.com/user-attachments/assets/5ba79d39-fa03-43f6-a3cc-08cb097a6cb5) | ![image](https://github.com/user-attachments/assets/eab6738b-060b-4ca5-8f47-2261fecbe554) |


* ATS test - Manual

_environment:_ Windows 11

_tool:_ Narrator

[test_narrator_windows.webm](https://github.com/user-attachments/assets/571119b8-581d-4fd5-a568-0f0b86803258)

_ps: The website is in Portuguese (pt-BR), but my personal computer is set to English. Therefore, the narrator reads the Bitwarden tool in English and the website in Portuguese_

* Lighthouse test - Automated

![image](https://github.com/user-attachments/assets/5aa85b2f-5e0b-4516-a7c5-0230e633e6a1)

# Backend

## Brainstorming and Prototyping

- Database modeling

![Screenshot 2024-06-02 213350](https://github.com/rogigs/bank-me/assets/49894949/2be7ce4f-3997-4157-ac14-ec3571e3af5a)

- Definition of contract
- Architecture
  - Layers

