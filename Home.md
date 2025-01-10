# Frontend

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

* Semantic HTML and ARIA

![image](https://github.com/user-attachments/assets/081d8e7f-fff9-4983-be82-5b2966010b70)
_Caption: Code of the IntroductionLogin component that is used on the login page_

### Forms

* Ensuring that users recognize errors by using descriptive colors and names (useful for assistive technology)

![Captura de tela 2025-01-08 232748](https://github.com/user-attachments/assets/d6eba898-fdde-4258-9d98-98115465ba33)

* Keyboard Accessibility - page elements are interactive with the keyboard

https://github.com/user-attachments/assets/4183419e-6a7c-46b3-92df-6ddbe8b2c696




