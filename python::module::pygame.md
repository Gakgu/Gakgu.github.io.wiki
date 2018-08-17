# 모듈 사용하기
```
import pygame

pygame.init()
surface = pygame.display.set_mode((640, 480, pygame.RESIZABLE))
```

# 이미지 그리기
```
import pygame

pygame.init()
surface = pygame.display.set_mode((640, 480), pygame.RESIZABLE)

image = pygame.image.load("./preview.png")
surface.blit(image, (0, 0), image.get_rect())

pygame.display.update()
```