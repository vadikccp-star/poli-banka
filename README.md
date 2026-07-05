import pygame
import sys

# 1. НАСТРОЙКА ШИРОКОГО ПОЛЯ (10 столбцов на 6 ступенек)
pygame.init()
WIDTH, HEIGHT = 600, 420  # Поле широкое, но компактное по высоте
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Политическая Игра: Широкое Поле")
clock = pygame.time.Clock()

COLS = 10
ROWS = 6
CELL_W = WIDTH // COLS
CELL_H = HEIGHT // ROWS

# Твоя точная шкала прибыли (6 ступенек)
INCOME = {1: 0, 2: 0.5, 3: 1, 4: 2, 5: 2.5, 6: 3}

# Лимит людей — 50
MAX_PEOPLE = 50
blue_people = 0
red_people = 0

# 2. СТАРТОВЫЕ ПОЗИЦИИ (на 10 столбцах)
# Синие (Ты — слева внизу)
blue_head = [0, 1]     # [столбец, ступенька]
blue_speaker = [1, 1]
# Красные (Враг — справа внизу)
red_head = [8, 1]
red_speaker = [9, 1]

# Новые заборы под широкое поле
fences = [
    (0, 2), (1, 2), (2, 2), (3, 2),  # Забор над твоим стартом
    (5, 3), (6, 3), (7, 3),          # Забор в центре
    (7, 2), (8, 2),                  # Забор над врагом
    (0, 5), (1, 5), (3, 5), (4, 5), (5, 5), (8, 5), (9, 5) # Барьер под Короной
]

current_turn = "blue_head"
speaker_submoves = 0  # Счётчик для двух шагов Спикера

def check_win():
    """Проверка победы по Короне или лимиту людей"""
    if blue_head[1] == 6 or blue_people >= MAX_PEOPLE:
        print(f"СИНИЕ ПОБЕДИЛИ! Людей: {int(blue_people)}")
        pygame.quit()
        sys.exit()
    elif red_head[1] == 6 or red_people >= MAX_PEOPLE:
        print(f"КРАСНЫЕ ПОБЕДИЛИ! Людей: {int(red_people)}")
        pygame.quit()
        sys.exit()

def move_unit(unit, dx, dy, is_speaker):
    """Движение фишек по правилам"""
    global current_turn, speaker_submoves, blue_people, red_people
    
    # Спикер ходит только ВБОК
    if is_speaker and dy != 0:
        return
        
    new_x = unit[0] + dx
    new_y = unit[1] + dy
    
    # Проверка границ поля (10х6)
    if not (0 <= new_x < COLS and 1 <= new_y <= ROWS):
        return
        
    # Проверка заборов
    if (new_x, new_y) in fences:
        print("Там преграда!")
        return

    # Делаем шаг
    unit[0] = new_x
    unit[1] = new_y
    
    # Очки Спикеру за каждый шаг вбок
    if is_speaker:
        if current_turn.startswith("blue"):
            blue_people = min(blue_people + INCOME[unit[1]], MAX_PEOPLE)
        else:
            red_people = min(red_people + INCOME[unit[1]], MAX_PEOPLE)

    # РОКИРОВКА СПИКЕРОВ
    if blue_speaker == red_speaker:
        blue_speaker, red_speaker = red_speaker, blue_speaker
        print("Рокировка Спикеров!")

    # СКАНДАЛ ГЛАВ (падают на 1 ступеньку в углы широкого поля)
    if blue_head == red_head:
        blue_head = [0, 1]
        red_head = [9, 1]
        print("Скандал! Главы упали в самый низ!")

    check_win()

    # СИСТЕМА ДВУХ ХОДОВ СПИКЕРА
    if is_speaker:
        speaker_submoves += 1
        if speaker_submoves < 2:
            print(f"Спикер: шаг {speaker_submoves}/2. Ходи ещё раз!")
            return
        else:
            speaker_submoves = 0

    # Передача хода
    turns = ["blue_head", "blue_speaker", "red_head", "red_speaker"]
    next_idx = (turns.index(current_turn) + 1) % 4
    current_turn = turns[next_idx]

# 3. ГЛАВНЫЙ ЦИКЛ
while True:
    screen.fill((255, 255, 255))
    
    # Рисуем сетку 10х6
    for y in range(1, ROWS + 1):
        pygame.draw.line(screen, (220, 220, 250), (0, HEIGHT - y*CELL_H), (WIDTH, HEIGHT - y*CELL_H), 1)
    for x in range(COLS):
        pygame.draw.line(screen, (220, 220, 250), (x*CELL_W, 0), (x*CELL_W, HEIGHT), 1)
        
    # Рисуем крестики
    for y in range(1, ROWS + 1):
        for x in range(COLS):
            if (x, y) in fences:
                pos_x = x * CELL_W + CELL_W // 2
                pos_y = HEIGHT - y * CELL_H + CELL_H // 2
                pygame.draw.line(screen, (255, 100, 100), (pos_x-12, pos_y-12), (pos_x+12, pos_y+12), 2)
                pygame.draw.line(screen, (255, 100, 100), (pos_x-12, pos_y+12), (pos_x+12, pos_y-12), 2)

    # Корона на 6-й ступеньке
    pygame.draw.polygon(screen, (255, 215, 0), [(WIDTH//2-25, HEIGHT-6*CELL_H-10), (WIDTH//2+25, HEIGHT-6*CELL_H-10), (WIDTH//2, HEIGHT-6*CELL_H-40)])

    # Управление
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()
            
        if event.type == pygame.KEYDOWN:
            dx, dy = 0, 0
            if event.key == pygame.K_LEFT: dx = -1
            if event.key == pygame.K_RIGHT: dx = 1
            if event.key == pygame.K_UP: dy = 1
            if event.key == pygame.K_DOWN: dy = -1
            
            if current_turn == "blue_head": move_unit(blue_head, dx, dy, False)
            elif current_turn == "blue_speaker": move_unit(blue_speaker, dx, dy, True)
            elif current_turn == "red_head": move_unit(red_head, dx, dy, False)
            elif current_turn == "red_speaker": move_unit(red_speaker, dx, dy, True)

            # Заталкивание (на Пробел)
            if blue_head[0] == blue_speaker[0] and blue_head[1] == blue_speaker[1] + 1:
                if event.key == pygame.K_SPACE and current_turn == "blue_speaker":
                    blue_speaker[1] += 1
                    speaker_submoves = 0
                    current_turn = "red_head"
                    print("Глава затолкнул Спикера!")

    # 4. ОТРИСОВКА ЖЁЛТОГО ГЛАВЫ
    try:
        head_surface = pygame.image.load("head.png")
        head_surface = pygame.transform.scale(head_surface, (CELL_W - 6, CELL_H - 6))
        screen.blit(head_surface, (blue_head[0]*CELL_W + 3, HEIGHT - blue_head[1]*CELL_H + 3))
    except:
        b_head_pos = (blue_head[0]*CELL_W + CELL_W//2, HEIGHT - blue_head[1]*CELL_H + CELL_H//2)
        pygame.draw.circle(screen, (0, 0, 0), b_head_pos, 18)
        pygame.draw.circle(screen, (255, 255, 0), b_head_pos, 16)

    # Синий Спикер
    b_spk_pos = (blue_speaker[0]*CELL_W + CELL_W//2, HEIGHT - blue_speaker[1]*CELL_H + CELL_H//2)
    pygame.draw.circle(screen, (0, 0, 255), b_spk_pos, 14)

    # Враги (Красные)
    r_head_pos = (red_head[0]*CELL_W + CELL_W//2, HEIGHT - red_head[1]*CELL_H + CELL_H//2)
    pygame.draw.circle(screen, (150, 0, 0), r_head_pos, 16)
    r_spk_pos = (red_speaker[0]*CELL_W + CELL_W//2, HEIGHT - red_speaker[1]*CELL_H + CELL_H//2)
    pygame.draw.circle(screen, (255, 0, 0), r_spk_pos, 14)

    # Инфо-панель
    font = pygame.font.SysFont(None, 22)
    text = font.render(f"Ход: {current_turn} | Синие: {int(blue_people)}/{MAX_PEOPLE} | Красные: {int(red_people)}/{MAX_PEOPLE}", True, (0, 0, 0))
    screen.blit(text, (10, 10))

    pygame.display.flip()
    clock.tick(30)
