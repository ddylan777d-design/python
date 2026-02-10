# python
import pygame
import random
import math
import sys
import json
from pygame import mixer

# Initialize pygame
pygame.init()
pygame.key.set_repeat(300, 100)  # 300ms delay, 100ms interval between repeats
mixer.init()

# Screen dimensions
SCREEN_WIDTH = 1200
SCREEN_HEIGHT = 900
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Alien Invasion")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)
PURPLE = (128, 0, 128)
YELLOW = (255, 255, 0)
CYAN = (0, 255, 255)
ORANGE = (255, 165, 0)
PINK = (255, 105, 180)
LIGHT_BLUE = (173, 216, 230)
GOLD = (255, 215, 0)
SILVER = (192, 192, 192)
GRAY = (128, 128, 128)
DARK_RED = (139, 0, 0)

# Game states
MENU = 0
PLAYING = 1
SHOP = 2
GAME_OVER = 3
UPGRADE = 4
LOAD_GAME = 5
SHIP_SELECT = 6
LEVEL_SELECT = 7
selected_upgrade = 0 
upgrade_level = 9

# Fonts
title_font = pygame.font.SysFont("comicsansms", 64)
font = pygame.font.SysFont("comicsansms", 32)
small_font = pygame.font.SysFont("comicsansms", 24)

# Save file path
SAVE_FILE = "alien_invasion_save.json"
AUTO_SAVE_INTERVAL = 30000  # Auto-save every 30 seconds

# Create stars for background
stars = []
for i in range(100):
    x = random.randint(0, SCREEN_WIDTH)
    y = random.randint(0, SCREEN_HEIGHT)
    size = random.randint(1, 3)
    brightness = random.randint(100, 255)
    speed = random.uniform(0.1, 0.5)
    stars.append([x, y, size, brightness, speed])

# Load images (placeholder code - you'd need actual image files)
def load_image(name, size=None):
    try:
        image = pygame.image.load(f"images/{name}.png").convert_alpha()
        if size:
            image = pygame.transform.scale(image, size)
        return image
    except:
        # Create a placeholder image if loading fails
        surf = pygame.Surface((50, 50) if not size else size)
        surf.fill(BLACK)  # Transparent background
        
        # Player ships
        if "player_speed" in name:
            pygame.draw.polygon(surf, BLUE, [(25, 5), (45, 25), (25, 45), (5, 25)])
        elif "player_tank" in name:
            pygame.draw.rect(surf, GREEN, (10, 10, 30, 30))
            pygame.draw.rect(surf, YELLOW, (20, 5, 10, 40))
        elif "player_balanced" in name:
            pygame.draw.polygon(surf, YELLOW, [(25, 5), (40, 40), (25, 30), (10, 40)])
        elif "player_sniper" in name:
            pygame.draw.polygon(surf, PURPLE, [(25, 5), (40, 20), (25, 45), (10, 20)])
        elif "player_stealth" in name:
            pygame.draw.polygon(surf, SILVER, [(25, 5), (40, 25), (25, 45), (10, 25)])
            pygame.draw.ellipse(surf, BLACK, (15, 15, 20, 20))
        elif "player_heavy" in name:
            pygame.draw.rect(surf, RED, (5, 10, 40, 30))
            pygame.draw.rect(surf, ORANGE, (15, 5, 20, 40))
        elif "player_shiny" in name:
            surf = pygame.Surface((60, 60) if not size else size, pygame.SRCALPHA)
            pygame.draw.polygon(surf, (0, 255, 255), [(30, 5), (55, 30), (30, 55), (5, 30)])
            pygame.draw.circle(surf, (255, 255, 255), (30, 30), 10)
            pygame.draw.circle(surf, (255, 215, 0), (30, 30), 6)
            # Add shiny effect
            for i in range(5):
                pygame.draw.circle(surf, (255, 255, 255, 80), (30, 30), 15 + i*3, 1)
            return surf
            
        # Alien ships - Enhanced boss appearance
        elif "alien_boss" in name:
            # Create a larger, more detailed boss
            if size:
                boss_size = size
            else:
                boss_size = (120, 120)  # Larger default size for boss
                
            surf = pygame.Surface(boss_size, pygame.SRCALPHA)
            
            # Main body - menacing red with dark accents
            pygame.draw.polygon(surf, DARK_RED, [(boss_size[0]//2, 10), 
                                               (boss_size[0]-10, boss_size[1]//2), 
                                               (boss_size[0]//2, boss_size[1]-10), 
                                               (10, boss_size[1]//2)])
            
            # Inner details
            pygame.draw.polygon(surf, RED, [(boss_size[0]//2, 20), 
                                          (boss_size[0]-20, boss_size[1]//2), 
                                          (boss_size[0]//2, boss_size[1]-20), 
                                          (20, boss_size[1]//2)])
            
            # Glowing core
            pygame.draw.circle(surf, YELLOW, (boss_size[0]//2, boss_size[1]//2), 15)
            pygame.draw.circle(surf, ORANGE, (boss_size[0]//2, boss_size[1]//2), 10)
            
            # Spikes/armor
            for i in range(8):
                angle = math.radians(i * 45)
                spike_length = 15
                start_x = boss_size[0]//2 + math.cos(angle) * 30
                start_y = boss_size[1]//2 + math.sin(angle) * 30
                end_x = boss_size[0]//2 + math.cos(angle) * (30 + spike_length)
                end_y = boss_size[1]//2 + math.sin(angle) * (30 + spike_length)
                pygame.draw.line(surf, GOLD, (start_x, start_y), (end_x, end_y), 3)
                
        elif "alien_grunt" in name:
            pygame.draw.polygon(surf, PURPLE, [(25, 5), (45, 25), (25, 45), (5, 25)])
        elif "alien_ranger" in name:
            pygame.draw.circle(surf, CYAN, (25, 25), 20)
            pygame.draw.circle(surf, ORANGE, (25, 25), 10)
        elif "alien_tank" in name:
            pygame.draw.rect(surf, ORANGE, (5, 5, 40, 40))
            pygame.draw.rect(surf, YELLOW, (15, 15, 20, 20))
        elif "alien_sniper" in name:
            pygame.draw.polygon(surf, PINK, [(25, 5), (40, 25), (25, 45), (10, 25)])
            pygame.draw.line(surf, WHITE, (25, 15), (25, 35), 2)
        elif "alien_swarmer" in name:
            pygame.draw.circle(surf, GREEN, (25, 25), 15)
            pygame.draw.circle(surf, YELLOW, (25, 25), 8)
        elif "alien_carrier" in name:
            pygame.draw.ellipse(surf, BLUE, (5, 10, 40, 30))
            pygame.draw.ellipse(surf, CYAN, (15, 5, 20, 40))
        elif "alien_elite" in name:
            pygame.draw.polygon(surf, GOLD, [(25, 5), (40, 25), (25, 45), (10, 25)])
            pygame.draw.polygon(surf, RED, [(25, 15), (35, 25), (25, 35), (15, 25)])
        
        return surf

# Load sounds (placeholder code)
def load_sound(name):
    try:
        return mixer.Sound(f"sounds/{name}.wav")
    except:
        return None

# Game classes
class Bullet:
    def __init__(self, x, y, damage, owner, dx=0, dy=5):
        if owner == "player":
            self.image = pygame.Surface((5, 10))
            self.image.fill(SILVER)
        else:
            self.image = pygame.Surface((5, 10))
            self.image.fill(RED)
        self.rect = self.image.get_rect()
        self.rect.centerx = x
        self.rect.centery = y
        self.damage = damage
        self.owner = owner
        self.dx = dx
        self.dy = dy if owner == "alien" else -dy
        
    def update(self):
        self.rect.x += self.dx
        self.rect.y += self.dy
        return self.rect.bottom < 0 or self.rect.top > SCREEN_HEIGHT or \
               self.rect.right < 0 or self.rect.left > SCREEN_WIDTH
        
    def draw(self, surface):
        surface.blit(self.image, self.rect)

class LightningAttack:
    def __init__(self, start_x, start_y, target_x, target_y, damage, intensity=1.0):
        self.start_pos = (start_x, start_y)
        self.targets = [(target_x, target_y)]
        self.damage = damage
        self.intensity = intensity
        self.lifetime = 18
        self.age = 0
        self.color = LIGHT_BLUE
        self.damaged_aliens = []
        self._damage_applied = False

    def add_chain(self, target_x, target_y):
        self.targets.append((target_x, target_y))

    def update(self, game_objects=None):
        self.age += 1
        # apply damage once (on creation / first update) using provided game_objects
        if game_objects and not self._damage_applied:
            for alien in game_objects.get("aliens", [])[:]:
                for tx, ty in self.targets:
                    if alien.rect.collidepoint(int(tx), int(ty)) and alien not in self.damaged_aliens:
                        applied = int(self.damage * self.intensity)
                        alien.health -= applied
                        self.damaged_aliens.append(alien)
                        if alien.health <= 0:
                            coin = Coin(alien.rect.centerx, alien.rect.centery, alien.coin_value)
                            game_objects["coins"].append(coin)
                            try:
                                game_objects["aliens"].remove(alien)
                            except ValueError:
                                pass
            self._damage_applied = True
        return self.age >= self.lifetime

    def draw(self, surface):
        for i in range(len(self.targets)):
            if i == 0:
                self.draw_lightning_bolt(surface, self.start_pos, self.targets[0])
            else:
                self.draw_lightning_bolt(surface, self.targets[i-1], self.targets[i])

    def draw_lightning_bolt(self, surface, start, end):
        dx = end[0] - start[0]
        dy = end[1] - start[1]
        distance = math.sqrt(dx*dx + dy*dy)
        points = [start]
        num_segments = max(5, int(distance / 18))
        for i in range(1, num_segments):
            x = start[0] + (dx * i / num_segments)
            y = start[1] + (dy * i / num_segments)
            if i < num_segments - 1:
                x += random.randint(-8, 8)
                y += random.randint(-8, 8)
            points.append((x, y))
        points.append(end)

        if len(points) > 1:
            # layered glow + core
            pygame.draw.lines(surface, (30, 144, 255), False, points, 8)  # outer glow
            pygame.draw.lines(surface, self.color, False, points, 4)     # main bolt
            pygame.draw.lines(surface, WHITE, False, points, 1)          # core
            # small sparks
            for p in points[1:-1]:
                if random.random() < 0.12:
                    sx = int(p[0] + random.randint(-3,3))
                    sy = int(p[1] + random.randint(-3,3))
                    pygame.draw.circle(surface, YELLOW, (sx, sy), 2)

class Coin:
    def __init__(self, x, y, value):
        self.image = pygame.Surface((20, 20))
        self.image.fill(YELLOW)
        pygame.draw.circle(self.image, (255, 215, 0), (10, 10), 8)
        self.rect = self.image.get_rect()
        self.rect.centerx = x
        self.rect.centery = y
        self.value = value
        self.speed = 2
        
    def update(self, player):
        dx = player.rect.centerx - self.rect.centerx
        dy = player.rect.centery - self.rect.centery
        dist = max(1, math.sqrt(dx*dx + dy*dy))
        self.rect.x += (dx / dist) * self.speed
        self.rect.y += (dy / dist) * self.speed
        
        if self.rect.colliderect(player.rect):
            player.coins += self.value
            coin_sound = load_sound("coin")
            if coin_sound:
                coin_sound.play()
            return True
        return False
        
    def draw(self, surface):
        surface.blit(self.image, self.rect)

class SuperAttack:
    def __init__(self, name, cooldown, effect):
        self.name = name
        self.cooldown = cooldown
        self.last_used = 0
        self.effect = effect
        
    def activate(self, game_objects):
        self.effect.activate(game_objects)

class BuffEffect:
    def __init__(self, stat, value, duration):
        self.stat = stat
        self.value = value
        self.duration = duration
        self.original_value = None
        
    def apply(self, target):
        if self.stat == "speed":
            self.original_value = target.speed
            target.speed += self.value
        elif self.stat == "damage":
            self.original_value = target.damage
            target.damage += self.value
        elif self.stat == "fire_rate":
            self.original_value = target.fire_rate
            target.fire_rate += self.value
        elif self.stat == "health":
            target.health = min(target.max_health, target.health + self.value)
            
    def remove(self, target):
        if self.stat == "speed" and self.original_value is not None:
            target.speed = self.original_value
        elif self.stat == "damage" and self.original_value is not None:
            target.damage = self.original_value
        elif self.stat == "fire_rate" and self.original_value is not None:
            target.fire_rate = self.original_value

class SuperAttackEffect:
    def __init__(self, attack_type, damage, duration=0):
        self.attack_type = attack_type
        self.damage = damage
        self.duration = duration
        
    def activate(self, game_objects):
        if self.attack_type == "screen_clear":
            for alien in game_objects["aliens"][:]:
                coin = Coin(alien.rect.centerx, alien.rect.centery, alien.coin_value)
                game_objects["coins"].append(coin)
                game_objects["aliens"].remove(alien)
            game_objects["bullets"] = [b for b in game_objects["bullets"] if b.owner == "player"]
        elif self.attack_type == "damage_boost":
            player = game_objects["player"]
            buff = BuffEffect("damage", self.damage, self.duration)
            player.apply_buff(f"super_{self.attack_type}", self.duration, buff)
        elif self.attack_type == "rapid_fire":
            player = game_objects["player"]
            buff = BuffEffect("fire_rate", 1.0, self.duration)
            player.apply_buff(f"super_{self.attack_type}", self.duration, buff)

class Player:
    def __init__(self, ship_type="balanced"):
        self.ship_type = ship_type
        
        if ship_type == "speed":
            self.image = load_image("player_speed", (40, 40))
            self.speed = 10
            self.max_health = 80
            self.health = self.max_health
            self.damage = 10
            self.fire_rate = 0.7
            self.special_ability = "rapid_fire"
        elif ship_type == "tank":
            self.image = load_image("player_tank", (60, 60))
            self.speed = 5
            self.max_health = 150
            self.health = self.max_health
            self.damage = 15
            self.fire_rate = 0.4
            self.special_ability = "shield"
        elif ship_type == "sniper":
            self.image = load_image("player_sniper", (45, 45))
            self.speed = 10
            self.max_health = 90
            self.health = self.max_health
            self.damage = 18
            self.fire_rate = 0.3
            self.special_ability = "piercing_shot"
        elif ship_type == "stealth":
            self.image = load_image("player_stealth", (40, 40))
            self.speed = 9
            self.max_health = 70
            self.health = self.max_health
            self.damage = 12
            self.fire_rate = 0.6
            self.special_ability = "invisibility"
        elif ship_type == "heavy":
            self.image = load_image("player_heavy", (65, 65))
            self.speed = 6
            self.max_health = 2000
            self.health = self.max_health
            self.damage = 2000
            self.fire_rate = 5000
            self.special_ability = "area_damage"
        elif ship_type == "shiny":
            self.image = load_image("player_shiny", (60, 60))
            self.speed = 9
            self.max_health = 110000
            self.health = self.max_health
            self.damage = 35
            self.fire_rate = 3992634623462346234234623462346
            self.special_ability = "shine_burst"
        else:
            self.image = load_image("player_balanced", (50, 50))
            self.speed = 8
            self.max_health = 100
            self.health = self.max_health
            self.damage = 13
            self.fire_rate = 0.5
            self.special_ability = "damage_boost"
            
        self.rect = self.image.get_rect()
        self.rect.centerx = SCREEN_WIDTH // 2
        self.rect.bottom = SCREEN_HEIGHT - 10
        self.coins = 0
        self.last_shot = 0
        self.last_lightning = 0  # Separate timer for lightning
        self.super_attacks = []
        self.active_buffs = {}
        self.ability_cooldown = 0
        self.ability_active = False
        self.ability_duration = 0
        self.has_lightning = False

    def update(self, keys, current_time, game_objects):
        if keys[pygame.K_LEFT] and self.rect.left > 0:
            self.rect.x -= self.speed
        if keys[pygame.K_RIGHT] and self.rect.right < SCREEN_WIDTH:
            self.rect.x += self.speed
        if keys[pygame.K_UP] and self.rect.top > 0:
            self.rect.y -= self.speed
        if keys[pygame.K_DOWN] and self.rect.bottom < SCREEN_HEIGHT:
            self.rect.y += self.speed
            
        if keys[pygame.K_SPACE] and current_time - self.last_shot > 1000 / self.fire_rate:
            self.shoot(game_objects)
            self.last_shot = current_time
            
        if keys[pygame.K_LSHIFT] and current_time - self.ability_cooldown > 15000 and not self.ability_active:
            self.activate_special_ability(current_time)
            
        # Lightning attack with separate cooldown
        if keys[pygame.K_e] and self.has_lightning and current_time - self.last_lightning > 2000:  # 2 second cooldown
            self.lightning_attack(game_objects)
            self.last_lightning = current_time
            
        if self.ability_active and current_time - self.ability_duration > 5000:
            self.deactivate_special_ability()
            
        self.update_buffs(current_time)

    def update_buffs(self, current_time):
        expired_buffs = []
        for buff_name, buff_data in self.active_buffs.items():
            if current_time >= buff_data["end_time"]:
                expired_buffs.append(buff_name)
                
        for buff_name in expired_buffs:
            self.remove_buff(buff_name)
            del self.active_buffs[buff_name]

    def apply_buff(self, buff_name, duration, effect):
        self.active_buffs[buff_name] = {
            "end_time": pygame.time.get_ticks() + duration,
            "effect": effect
        }
        effect.apply(self)

    def remove_buff(self, buff_name):
        effect = self.active_buffs[buff_name]["effect"]
        effect.remove(self)

    def activate_special_ability(self, current_time):
        self.ability_active = True
        self.ability_duration = current_time
        self.ability_cooldown = current_time
        
        if self.special_ability == "rapid_fire":
            buff = BuffEffect("fire_rate", 1.0, 5000)
            self.apply_buff("special_rapid_fire", 5000, buff)
        elif self.special_ability == "shield":
            buff = BuffEffect("health", 0, 5000)
            self.apply_buff("special_shield", 5000, buff)
        elif self.special_ability == "damage_boost":
            buff = BuffEffect("damage", 10, 5000)
            self.apply_buff("special_damage_boost", 5000, buff)
        elif self.special_ability == "piercing_shot":
            buff = BuffEffect("damage", 5, 5000)
            self.apply_buff("special_piercing_shot", 5000, buff)
        elif self.special_ability == "invisibility":
            buff = BuffEffect("health", 0, 3000)
            self.apply_buff("special_invisibility", 3000, buff)
        elif self.special_ability == "area_damage":
            buff = BuffEffect("damage", 8, 5000)
            self.apply_buff("special_area_damage", 5000, buff)
            
    def deactivate_special_ability(self):
        self.ability_active = False

    def shoot(self, game_objects):
        if self.ship_type == "speed":
            bullet1 = Bullet(self.rect.centerx - 10, self.rect.top, self.damage, "player")
            bullet2 = Bullet(self.rect.centerx + 10, self.rect.top, self.damage, "player")
            game_objects["bullets"].extend([bullet1, bullet2])
        elif self.ship_type == "tank":
            bullet = Bullet(self.rect.centerx, self.rect.top, self.damage, "player", 0, 7)
            game_objects["bullets"].append(bullet)
        elif self.ship_type == "sniper":
            bullet = Bullet(self.rect.centerx, self.rect.top, self.damage * 2, "player", 0, 10)
            bullet.image = pygame.Surface((3, 20))
            bullet.image.fill(CYAN)
            game_objects["bullets"].append(bullet)
        elif self.ship_type == "stealth":
            bullet = Bullet(self.rect.centerx, self.rect.top, self.damage, "player")
            bullet.image = pygame.Surface((4, 12))
            bullet.image.fill(SILVER)
            game_objects["bullets"].append(bullet)
        elif self.ship_type == "heavy":
            bullet1 = Bullet(self.rect.centerx - 15, self.rect.top, self.damage, "player", -1, 6)
            bullet2 = Bullet(self.rect.centerx + 15, self.rect.top, self.damage, "player", 1, 6)
            bullet3 = Bullet(self.rect.centerx, self.rect.top, self.damage, "player", 0, 6)
            game_objects["bullets"].extend([bullet1, bullet2, bullet3])
        elif self.ship_type == "shiny":
            # Shoots 10 shiny bullets in a fast, damaging spread
            for i in range(10):
                angle = -30 + i * 6  # Spread from -30 to +30 degrees
                rad = math.radians(angle)
                dx = math.sin(rad) * 6          # horizontal speed
                dy_mag = math.cos(rad) * 14     # positive magnitude -> Bullet will negate for player
                bullet = Bullet(self.rect.centerx, self.rect.top, int(self.damage * 1.5), "player", dx, dy_mag)
                # Make bullet shiny
                bullet.image = pygame.Surface((8, 18), pygame.SRCALPHA)
                pygame.draw.ellipse(bullet.image, (255, 255, 255), (0, 0, 8, 18))
                pygame.draw.ellipse(bullet.image, (0, 255, 255), (2, 2, 4, 14))
                pygame.draw.ellipse(bullet.image, (255, 215, 0, 160), (1, 1, 6, 16))
                pygame.draw.circle(bullet.image, (255, 255, 200, 200), (4, 4), 2)
                game_objects["bullets"].append(bullet)
        else:  # balanced
            bullet = Bullet(self.rect.centerx, self.rect.top, self.damage, "player")
            game_objects["bullets"].append(bullet)
            
        shoot_sound = load_sound("shoot")
        if shoot_sound:
            shoot_sound.play()
            
    def lightning_attack(self, game_objects):
        if game_objects["aliens"]:
            # Find the closest alien to the player
            closest_alien = min(game_objects["aliens"], key=lambda a: 
                               math.sqrt((a.rect.centerx - self.rect.centerx)**2 + 
                                        (a.rect.centery - self.rect.centery)**2))
            
            # Create lightning attack
            lightning = LightningAttack(self.rect.centerx, self.rect.top, 
                                      closest_alien.rect.centerx, closest_alien.rect.centery, 
                                      self.damage * 3)
            
            # Damage the first target
            closest_alien.health -= self.damage * 3
            lightning.damaged_aliens.append(closest_alien)
            
            # Chain to nearby aliens (up to 3 additional targets)
            chain_targets = []
            for alien in game_objects["aliens"]:
                if alien != closest_alien and len(chain_targets) < 3:
                    dist = math.sqrt((alien.rect.centerx - closest_alien.rect.centerx)**2 +
                                   (alien.rect.centery - closest_alien.rect.centery)**2)
                    if dist < 150:  # Chain range
                        chain_targets.append(alien)
                        lightning.add_chain(alien.rect.centerx, alien.rect.centery)
                        alien.health -= self.damage * 2
                        lightning.damaged_aliens.append(alien)
            
            game_objects["lightning_attacks"].append(lightning)
            
            lightning_sound = load_sound("lightning")
            if lightning_sound:
                lightning_sound.play()
                
    def draw(self, surface):
        if self.special_ability == "invisibility" and self.ability_active:
            # Draw with transparency when invisible
            temp_surface = self.image.copy()
            temp_surface.set_alpha(100)
            surface.blit(temp_surface, self.rect)
        else:
            surface.blit(self.image, self.rect)
            
        # Draw health bar
        health_width = int((self.health / self.max_health) * 50)
        pygame.draw.rect(surface, RED, (self.rect.x, self.rect.bottom + 5, 50, 5))
        pygame.draw.rect(surface, GREEN, (self.rect.x, self.rect.bottom + 5, health_width, 5))

class Alien:
    def __init__(self, alien_type, level=1):
        self.alien_type = alien_type
        self.level = level
        
        if alien_type == "grunt":
            self.image = load_image("alien_grunt", (40, 40))
            self.speed = random.uniform(1.0, 2.0)
            self.max_health = 30 + (level * 5)
            self.health = self.max_health
            self.damage = 5 + level
            self.fire_rate = 1.5 - (level * 0.1)
            self.coin_value = 1 + level
        elif alien_type == "ranger":
            self.image = load_image("alien_ranger", (35, 35))
            self.speed = random.uniform(1.5, 2.5)
            self.max_health = 20 + (level * 4)
            self.health = self.max_health
            self.damage = 4 + level
            self.fire_rate = 2.0 - (level * 0.1)
            self.coin_value = 2 + level
        elif alien_type == "tank":
            self.image = load_image("alien_tank", (60, 60))
            self.speed = random.uniform(0.5, 1.5)
            self.max_health = 60 + (level * 8)
            self.health = self.max_health
            self.damage = 8 + level
            self.fire_rate = 1.0 - (level * 0.05)
            self.coin_value = 3 + level
        elif alien_type == "boss":
            # Make boss larger and more imposing
            self.image = load_image("alien_boss", (150, 150))  # Increased size
            self.speed = random.uniform(0.3, 0.8)  # Slightly faster
            self.max_health = 300 + (level * 50)  # More health
            self.health = self.max_health
            self.damage = 20 + level * 2  # More damage
            self.fire_rate = 0.6 - (level * 0.02)  # Faster firing
            self.coin_value = 50 + (level * 10)  # More coins
        elif alien_type == "sniper":
            self.image = load_image("alien_sniper", (30, 30))
            self.speed = random.uniform(1.0, 2.0)
            self.max_health = 25 + (level * 4)
            self.health = self.max_health
            self.damage = 10 + level
            self.fire_rate = 0.5 - (level * 0.02)
            self.coin_value = 4 + level
        elif alien_type == "swarmer":
            self.image = load_image("alien_swarmer", (25, 25))
            self.speed = random.uniform(2.0, 3.0)
            self.max_health = 15 + (level * 3)
            self.health = self.max_health
            self.damage = 3 + level
            self.fire_rate = 3.0 - (level * 0.15)
            self.coin_value = 1 + level
        elif alien_type == "carrier":
            self.image = load_image("alien_carrier", (80, 80))
            self.speed = random.uniform(0.7, 1.2)
            self.max_health = 120 + (level * 15)
            self.health = self.max_health
            self.damage = 7 + level
            self.fire_rate = 1.2 - (level * 0.06)
            self.coin_value = 8 + level
        elif alien_type == "elite":
            self.image = load_image("alien_elite", (50, 50))
            self.speed = random.uniform(1.2, 2.0)
            self.max_health = 45 + (level * 6)
            self.health = self.max_health
            self.damage = 12 + level
            self.fire_rate = 0.7 - (level * 0.04)
            self.coin_value = 6 + level
        else:
            self.image = load_image("alien_grunt", (40, 40))
            self.speed = random.uniform(1.0, 2.0)
            self.max_health = 30
            self.health = self.max_health
            self.damage = 5
            self.fire_rate = 1.5
            self.coin_value = 1
            
        self.rect = self.image.get_rect()
        self.rect.x = random.randint(0, max(0, SCREEN_WIDTH - self.rect.width))
        # Spawn inside the visible play area (not above the screen).
        # Keep a small top margin to avoid HUD overlap and spawn within the top half.
        min_y = 50
        max_spawn_y = max(min_y, SCREEN_HEIGHT // 2)
        y_limit = max(min_y, max_spawn_y - self.rect.height)
        self.rect.y = random.randint(min_y, y_limit)
        self.last_shot = 0
        self.move_pattern = random.choice(["horizontal", "zigzag", "vertical", "circle"])
        self.pattern_timer = 0
        self.pattern_direction = random.choice([-1, 1])
        
    def update(self, current_time, player):
        # Movement patterns
        if self.move_pattern == "horizontal":
            self.rect.x += self.speed * self.pattern_direction
            if self.rect.right > SCREEN_WIDTH or self.rect.left < 0:
                self.pattern_direction *= -1
                self.rect.y += 20
        elif self.move_pattern == "zigzag":
            self.rect.x += self.speed * self.pattern_direction
            self.rect.y += self.speed * 0.5
            if self.rect.right > SCREEN_WIDTH or self.rect.left < 0:
                self.pattern_direction *= -1
        elif self.move_pattern == "vertical":
            self.rect.y += self.speed
            if self.rect.top > SCREEN_HEIGHT:
                self.rect.y = -self.rect.height
                self.rect.x = random.randint(0, SCREEN_WIDTH - self.rect.width)
        elif self.move_pattern == "circle":
            self.pattern_timer += 0.05
            self.rect.x = self.rect.x + math.cos(self.pattern_timer) * self.speed * 2
            self.rect.y += self.speed * 0.7
            
        # Keep aliens on screen
        if self.rect.left < 0:
            self.rect.left = 0
        if self.rect.right > SCREEN_WIDTH:
            self.rect.right = SCREEN_WIDTH
            
        # Shooting logic
        if current_time - self.last_shot > 1000 / self.fire_rate:
            self.shoot()
            self.last_shot = current_time
            
        return self.rect.top > SCREEN_HEIGHT
        
    def shoot(self):
        if self.alien_type == "grunt":
            bullet = Bullet(self.rect.centerx, self.rect.bottom, self.damage, "alien")
            game_objects["bullets"].append(bullet)
        elif self.alien_type == "ranger":
            bullet1 = Bullet(self.rect.centerx - 10, self.rect.bottom, self.damage, "alien", -1)
            bullet2 = Bullet(self.rect.centerx + 10, self.rect.bottom, self.damage, "alien", 1)
            game_objects["bullets"].extend([bullet1, bullet2])
        elif self.alien_type == "tank":
            bullet = Bullet(self.rect.centerx, self.rect.bottom, self.damage, "alien", 0, 7)
            game_objects["bullets"].append(bullet)
        elif self.alien_type == "boss":
            # Boss shoots more bullets in a wider pattern
            for i in range(-3, 4):
                bullet = Bullet(self.rect.centerx, self.rect.bottom, self.damage, "alien", i * 0.7)
                # Make boss bullets larger and more visible
                bullet.image = pygame.Surface((8, 15))
                bullet.image.fill(RED)
                pygame.draw.rect(bullet.image, ORANGE, (1, 1, 6, 13))
                game_objects["bullets"].append(bullet)
        elif self.alien_type == "sniper":
            # Sniper aliens aim at player
            if game_objects["player"]:
                player_x = game_objects["player"].rect.centerx
                player_y = game_objects["player"].rect.centery
                dx = player_x - self.rect.centerx
                dy = player_y - self.rect.centery
                dist = max(1, math.sqrt(dx*dx + dy*dy))
                bullet = Bullet(self.rect.centerx, self.rect.bottom, self.damage, "alien", 
                              dx/dist * 3, dy/dist * 3)
                bullet.image = pygame.Surface((3, 15))
                bullet.image.fill(PURPLE)
                game_objects["bullets"].append(bullet)
        elif self.alien_type == "swarmer":
            bullet = Bullet(self.rect.centerx, self.rect.bottom, self.damage, "alien")
            game_objects["bullets"].append(bullet)
        elif self.alien_type == "carrier":
            # Carrier aliens spawn smaller aliens more frequently
            if random.random() < 0.05:  # Increased from 2% to 5% chance to spawn a swarmer
                swarmer = Alien("swarmer", max(1, self.level - 1))
                swarmer.rect.centerx = self.rect.centerx
                swarmer.rect.centery = self.rect.bottom
                game_objects["aliens"].append(swarmer)
        elif self.alien_type == "elite":
            for angle in range(0, 360, 45):
                rad = math.radians(angle)
                dx = math.cos(rad) * 2
                dy = math.sin(rad) * 2
                bullet = Bullet(self.rect.centerx, self.rect.centery, self.damage, "alien", dx, dy)
                game_objects["bullets"].append(bullet)
                
        alien_shoot_sound = load_sound("alien_shoot")
        if alien_shoot_sound:
            alien_shoot_sound.play()
            
    def draw(self, surface):
        surface.blit(self.image, self.rect)
        
        # Draw health bar
        health_width = int((self.health / self.max_health) * self.rect.width)
        pygame.draw.rect(surface, RED, (self.rect.x, self.rect.y - 10, self.rect.width, 5))
        pygame.draw.rect(surface, GREEN, (self.rect.x, self.rect.y - 10, health_width, 5))
        
        # Draw level indicator for elite aliens and boss
        if self.alien_type in ["elite", "boss"]:
            level_text = small_font.render(f"Lvl {self.level}", True, YELLOW)
            surface.blit(level_text, (self.rect.centerx - level_text.get_width()//2, self.rect.y - 25))
            
        # Special effects for boss
        if self.alien_type == "boss":
            # Draw a pulsing glow effect around the boss
            pulse = (math.sin(pygame.time.get_ticks() * 0.01) + 1) * 5
            glow_rect = self.rect.inflate(pulse * 2, pulse * 2)
            pygame.draw.ellipse(surface, (255, 100, 100, 100), glow_rect, 3)

class Upgrade:
    def __init__(self, name, description, cost, effect, max_level=5):
        self.name = name
        self.description = description
        self.cost = cost
        self.effect = effect
        self.level = 0
        self.max_level = max_level
        
    def apply(self, player):
        if self.level < self.max_level and player.coins >= self.cost:
            player.coins -= self.cost
            self.level += 1
            self.cost = int(self.cost * 1.5)  # Cost increases with each level
            
            if self.name == "Health":
                player.max_health += 20
                player.health = player.max_health
            elif self.name == "Damage":
                player.damage += 2
            elif self.name == "Fire Rate":
                player.fire_rate += 0.1
            elif self.name == "Speed":
                player.speed += 1
            elif self.name == "Lightning Attack":
                player.has_lightning = True
            elif self.name == "Special Cooldown":
                player.ability_cooldown = max(0, player.ability_cooldown - 1000)
                
            return True
        return False

# Game functions
def spawn_alien(wave_number):
    alien_types = ["grunt", "ranger", "tank", "sniper", "swarmer", "carrier", "elite"]
    weights = [0.25, 0.18, 0.15, 0.12, 0.12, 0.1, 0.08]  # Adjusted probabilities
    
    # Increase boss chance every 5 waves and make it more frequent
    if wave_number % 3 == 0:  # Changed from every 5 waves to every 3 waves
        alien_types.append("boss")
        # Reduce other probabilities less drastically
        weight_sum = sum(weights)
        weights = [w * 0.8 for w in weights]  # Only reduce by 20%
        weights.append(0.2)  # 20% chance for boss
    
    # Calculate level based on wave number
    level = 1 + (wave_number // 2)  # Level up faster
    
    alien_type = random.choices(alien_types, weights=weights, k=1)[0]
    return Alien(alien_type, level)

def spawn_wave(wave_number):
    # Significantly increase the number of enemies per wave
    base_aliens = 8  # Increased from 5
    wave_multiplier = 3  # Increased from 2
    num_aliens = base_aliens + wave_number * wave_multiplier
    
    # Add bonus enemies for higher waves
    if wave_number > 10:
        num_aliens += (wave_number - 10) * 2
    
    for _ in range(num_aliens):
        alien = spawn_alien(wave_number)
        game_objects["aliens"].append(alien)
        
    # Special wave events
    if wave_number % 5 == 0:
        # Every 5 waves, add an extra boss
        boss = Alien("boss", 1 + (wave_number // 3))
        game_objects["aliens"].append(boss)

def check_collisions():
    # Bullet-alien collisions
    for bullet in game_objects["bullets"][:]:
        if bullet.owner == "player":
            for alien in game_objects["aliens"][:]:
                if bullet.rect.colliderect(alien.rect):
                    alien.health -= bullet.damage
                    if bullet in game_objects["bullets"]:
                        game_objects["bullets"].remove(bullet)
                    if alien.health <= 0:
                        coin = Coin(alien.rect.centerx, alien.rect.centery, alien.coin_value)
                        game_objects["coins"].append(coin)
                        game_objects["aliens"].remove(alien)
                        explosion_sound = load_sound("explosion")
                        if explosion_sound:
                            explosion_sound.play()
                    break
                    
        # Bullet-player collisions
        elif bullet.owner == "alien" and game_objects["player"]:
            if bullet.rect.colliderect(game_objects["player"].rect):
                game_objects["player"].health -= bullet.damage
                if bullet in game_objects["bullets"]:
                    game_objects["bullets"].remove(bullet)
                hit_sound = load_sound("hit")
                if hit_sound:
                    hit_sound.play()
                    
    # Player-alien collisions
    if game_objects["player"]:
        for alien in game_objects["aliens"][:]:
            if alien.rect.colliderect(game_objects["player"].rect):
                game_objects["player"].health -= alien.damage * 0.5  # Reduced collision damage
                alien.health -= alien.max_health * 0.2  # Alien takes damage too
                if alien.health <= 0:
                    coin = Coin(alien.rect.centerx, alien.rect.centery, alien.coin_value)
                    game_objects["coins"].append(coin)
                    game_objects["aliens"].remove(alien)
                collision_sound = load_sound("collision")
                if collision_sound:
                    collision_sound.play()

def draw_hud():
    # Guard: if there's no player yet, don't try to access attributes
    if not game_objects.get("player"):
        return

    # Draw coins
    coin_text = font.render(f"Coins: {game_objects['player'].coins}", True, YELLOW)
    screen.blit(coin_text, (10, 10))
    
    # Draw wave number
    wave_text = font.render(f"Wave: {current_wave}", True, WHITE)
    screen.blit(wave_text, (SCREEN_WIDTH - wave_text.get_width() - 10, 10))
    
    # Draw enemy count
    enemy_text = font.render(f"Enemies: {len(game_objects['aliens'])}", True, RED)
    screen.blit(enemy_text, (SCREEN_WIDTH - enemy_text.get_width() - 10, 50))
    
    # Draw ability cooldown
    if game_objects["player"].ability_active:
        cooldown_text = font.render("Ability: ACTIVE", True, GREEN)
    else:
        cooldown_remaining = max(0, 15000 - (pygame.time.get_ticks() - game_objects['player'].ability_cooldown))
        cooldown_percent = cooldown_remaining / 15000
        cooldown_text = font.render(f"Ability: {int(cooldown_percent * 100)}%", True, 
                                  GREEN if cooldown_percent == 0 else RED)
    screen.blit(cooldown_text, (10, 50))
    
    # Draw lightning ability if available
    if game_objects["player"].has_lightning:
        lightning_text = font.render("Lightning: PRESS E", True, LIGHT_BLUE)
        screen.blit(lightning_text, (10, 90))

def draw_menu():
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    # Draw title
    title = title_font.render("ALIEN INVASION", True, GREEN)
    screen.blit(title, (SCREEN_WIDTH//2 - title.get_width()//2, 100))
    
    # Draw menu options
    options = ["Start Game", "Ship Select", "Level Select", "Load Game", "Quit"]
    for i, option in enumerate(options):
        color = WHITE if i != selected_menu_option else YELLOW
        option_text = font.render(option, True, color)
        screen.blit(option_text, (SCREEN_WIDTH//2 - option_text.get_width()//2, 250 + i*60))
    
    # Draw controls help
    controls_text = small_font.render("Controls: Arrow Keys to move, SPACE to shoot, SHIFT for special ability", True, LIGHT_BLUE)
    screen.blit(controls_text, (SCREEN_WIDTH//2 - controls_text.get_width()//2, SCREEN_HEIGHT - 50))

def draw_ship_select():
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    # Draw title
    title = title_font.render("SELECT SHIP", True, GREEN)
    screen.blit(title, (SCREEN_WIDTH//2 - title.get_width()//2, 50))
    
    # Draw ship options
    ship_types = [
        ("Balanced", "All-around capabilities"),
        ("Speed", "Fast with rapid fire"),
        ("Tank", "High health and damage"),
        ("Sniper", "Long-range high damage"),
        ("Stealth", "Quick with invisibility"),
        ("Heavy", "Slow but powerful"),
        ("Shiny", "Shoots 10 shiny bullets at once")
    ]
    
    for i, (ship_name, ship_desc) in enumerate(ship_types):
        color = WHITE if i != selected_ship else YELLOW
        name_text = font.render(ship_name, True, color)
        desc_text = small_font.render(ship_desc, True, LIGHT_BLUE)
        
        y_pos = 150 + i*70
        screen.blit(name_text, (SCREEN_WIDTH//2 - name_text.get_width()//2, y_pos))
        screen.blit(desc_text, (SCREEN_WIDTH//2 - desc_text.get_width()//2, y_pos + 40))
    
    # Draw back button
    back_text = font.render("Back", True, RED)
    screen.blit(back_text, (50, SCREEN_HEIGHT - 50))

def draw_level_select():
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    # Draw title
    title = title_font.render("SELECT LEVEL", True, GREEN)
    screen.blit(title, (SCREEN_WIDTH//2 - title.get_width()//2, 50))
    
    # Draw level options
    levels = ["Easy", "Medium", "Hard", "Insane"]
    for i, level in enumerate(levels):
        color = WHITE if i != selected_level else YELLOW
        level_text = font.render(level, True, color)
        screen.blit(level_text, (SCREEN_WIDTH//2 - level_text.get_width()//2, 150 + i*80))
    
    # Draw back button
    back_text = font.render("Back", True, RED)
    screen.blit(back_text, (50, SCREEN_HEIGHT - 50))

def draw_shop():
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    # Draw title
    title = title_font.render("UPGRADE SHOP", True, YELLOW)
    screen.blit(title, (SCREEN_WIDTH//2 - title.get_width()//2, 50))
    
    # Draw coins
    coin_text = font.render(f"Coins: {game_objects['player'].coins}", True, YELLOW)
    screen.blit(coin_text, (SCREEN_WIDTH - coin_text.get_width() - 20, 20))
    
    # Draw upgrades with selection indicator
    for i, upgrade in enumerate(upgrades):
        # Highlight selected upgrade
        if i == selected_upgrade:
            # Draw selection indicator
            pygame.draw.rect(screen, YELLOW, (SCREEN_WIDTH//2 - 200, 110 + i*80, 400, 70), 2)
            
        # Set color based on availability
        if upgrade.level < upgrade.max_level:
            color = GREEN if game_objects['player'].coins >= upgrade.cost else RED
        else:
            color = GRAY
            
        name_text = font.render(f"{upgrade.name} (Lvl {upgrade.level}/{upgrade.max_level})", True, color)
        desc_text = small_font.render(upgrade.description, True, WHITE)
        cost_text = small_font.render(f"Cost: {upgrade.cost} coins", True, YELLOW)
        
        y_pos = 120 + i*80
        screen.blit(name_text, (SCREEN_WIDTH//2 - name_text.get_width()//2, y_pos))
        screen.blit(desc_text, (SCREEN_WIDTH//2 - desc_text.get_width()//2, y_pos + 30))
        screen.blit(cost_text, (SCREEN_WIDTH//2 - cost_text.get_width()//2, y_pos + 55))
    
    # Draw instructions
    instructions = [
        "UP/DOWN: Select upgrade",
        "ENTER: Purchase selected upgrade",
        "ESC: Back to game"
    ]
    
    for i, instruction in enumerate(instructions):
        instr_text = small_font.render(instruction, True, LIGHT_BLUE)
        screen.blit(instr_text, (20, SCREEN_HEIGHT - 100 + i*25))
    
    # Draw back button
    back_text = font.render("Back to Game (ESC)", True, RED)
    screen.blit(back_text, (SCREEN_WIDTH//2 - back_text.get_width()//2, SCREEN_HEIGHT - 50))

def draw_game_over():
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    # Draw game over message
    title = title_font.render("GAME OVER", True, RED)
    screen.blit(title, (SCREEN_WIDTH//2 - title.get_width()//2, 150))
    
    # Draw score
    score_text = font.render(f"Wave: {current_wave}", True, WHITE)
    screen.blit(score_text, (SCREEN_WIDTH//2 - score_text.get_width()//2, 250))
    
    coins_text = font.render(f"Coins: {game_objects['player'].coins}", True, YELLOW)
    screen.blit(coins_text, (SCREEN_WIDTH//2 - coins_text.get_width()//2, 300))
    
    # Draw enemy count at game over
    enemies_killed_text = font.render(f"Enemies Defeated: {total_enemies_defeated}", True, GREEN)
    screen.blit(enemies_killed_text, (SCREEN_WIDTH//2 - enemies_killed_text.get_width()//2, 350))
    
    # Draw options
    options = ["Restart", "Main Menu", "Quit"]
    for i, option in enumerate(options):
        color = WHITE if i != selected_game_over_option else YELLOW
        option_text = font.render(option, True, color)
        screen.blit(option_text, (SCREEN_WIDTH//2 - option_text.get_width()//2, 400 + i*60))

def save_game():
    data = {
        "wave": current_wave,
        "player": {
            "ship_type": game_objects["player"].ship_type,
            "coins": game_objects["player"].coins,
            "health": game_objects["player"].health,
            "max_health": game_objects["player"].max_health,
            "damage": game_objects["player"].damage,
            "fire_rate": game_objects["player"].fire_rate,
            "speed": game_objects["player"].speed,
            "has_lightning": game_objects["player"].has_lightning
        },
        "upgrades": {upgrade.name: upgrade.level for upgrade in upgrades}
    }
    
    try:
        with open(SAVE_FILE, 'w') as f:
            json.dump(data, f)
        return True
    except:
        return False

def load_game():
    global current_wave
    
    try:
        with open(SAVE_FILE, 'r') as f:
            data = json.load(f)
            
        current_wave = data["wave"]
        
        # Create player with saved data
        player = Player(data["player"]["ship_type"])
        player.coins = data["player"]["coins"]
        player.health = data["player"]["health"]
        player.max_health = data["player"]["max_health"]
        player.damage = data["player"]["damage"]
        player.fire_rate = data["player"]["fire_rate"]
        player.speed = data["player"]["speed"]
        player.has_lightning = data["player"]["has_lightning"]
        
        game_objects["player"] = player
        
        # Apply upgrades
        for upgrade in upgrades:
            if upgrade.name in data["upgrades"]:
                upgrade.level = data["upgrades"][upgrade.name]
                # Apply the upgrade effects
                if upgrade.name == "Health":
                    player.max_health = 100 + (upgrade.level * 20)
                elif upgrade.name == "Damage":
                    player.damage = 10 + (upgrade.level * 2)
                elif upgrade.name == "Fire Rate":
                    player.fire_rate = 0.5 + (upgrade.level * 0.1)
                elif upgrade.name == "Speed":
                    player.speed = 8 + upgrade_level
                elif upgrade.name == "Lightning Attack":
                    player.has_lightning = True
                elif upgrade.name == "Special Cooldown":
                    player.ability_cooldown = max(0, player.ability_cooldown - 1000 * upgrade.level)
        
        return True
    except:
        return False

def reset_game():
    global current_wave, game_objects, upgrades, total_enemies_defeated
    
    current_wave = 1
    total_enemies_defeated = 0
    game_objects = {
        "player": Player(selected_ship_type),
        "aliens": [],
        "bullets": [],
        "coins": [],
        "lightning_attacks": []
    }
    
    # Create upgrades
    upgrades = [
        Upgrade("Health", "Increases maximum health by 20", 10, "health"),
        Upgrade("Damage", "Increases damage by 2", 15, "damage"),
        Upgrade("Fire Rate", "Increases fire rate by 0.1", 20, "fire_rate"),
        Upgrade("Speed", "Increases movement speed by 1", 25, "speed"),
        Upgrade("Lightning Attack", "Unlocks powerful lightning attack", 50, "lightning"),
        Upgrade("Special Cooldown", "Reduces special ability cooldown", 30, "special_cooldown", 3)
    ]
    
    # Spawn first wave
    spawn_wave(current_wave)

# Initialize game variables
current_state = MENU
selected_menu_option = 0
selected_ship = 0
selected_level = 0
selected_game_over_option = 0
selected_ship_type = "balanced"
current_wave = 1
last_auto_save = 0
total_enemies_defeated = 0  # Track total enemies defeated

# Create game objects
game_objects = {
    "player": None,
    "aliens": [],
    "bullets": [],
    "coins": [],
    "lightning_attacks": []
}

# Create upgrades
upgrades = [
    Upgrade("Health", "Increases maximum health by 20", 10, "health"),
    Upgrade("Damage", "Increases damage by 2", 15, "damage"),
    Upgrade("Fire Rate", "Increases fire rate by 0.1", 20, "fire_rate"),
    Upgrade("Speed", "Increases movement speed by 1", 25, "speed"),
    Upgrade("Lightning Attack", "Unlocks powerful lightning attack", 50, "lightning"),
    Upgrade("Special Cooldown", "Reduces special ability cooldown", 30, "special_cooldown", 3)
]

# Load background music
try:
    mixer.music.load("sounds/background.mp3")
    mixer.music.set_volume(0.5)
    mixer.music.play(-1)  # Loop indefinitely
except:
    pass

# Main game loop
clock = pygame.time.Clock()
running = True

while running:
    current_time = pygame.time.get_ticks()
    
    # Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        # KEYDOWN handling (all key logic must be inside this block)
        elif event.type == pygame.KEYDOWN:
            if current_state == MENU:
                if event.key == pygame.K_UP:
                    selected_menu_option = (selected_menu_option - 1) % 5
                    pygame.time.delay(150)
                elif event.key == pygame.K_DOWN:
                    selected_menu_option = (selected_menu_option + 1) % 5
                    pygame.time.delay(150)
                elif event.key == pygame.K_RETURN:
                    if selected_menu_option == 0:
                        # Ensure player and game state are initialized when starting
                        reset_game()
                        current_state = PLAYING
                    elif selected_menu_option == 1:  # Ship Select
                        current_state = SHIP_SELECT
                    elif selected_menu_option == 2:  # Level Select
                        current_state = LEVEL_SELECT
                    elif selected_menu_option == 3:  # Load Game
                        if load_game():
                            current_state = PLAYING
                    elif selected_menu_option == 4:  # Quit
                        running = False

            elif current_state == SHIP_SELECT:
                if event.key == pygame.K_UP:
                    selected_ship = (selected_ship - 1) % 7
                elif event.key == pygame.K_DOWN:
                    selected_ship = (selected_ship + 1) % 7
                elif event.key == pygame.K_RETURN:
                    ship_types = ["balanced", "speed", "tank", "sniper", "stealth", "heavy", "shiny"]
                    selected_ship_type = ship_types[selected_ship]
                    current_state = MENU
                elif event.key == pygame.K_ESCAPE:
                    current_state = MENU

            elif current_state == LEVEL_SELECT:
                if event.key == pygame.K_UP:
                    selected_level = (selected_level - 1) % 4
                elif event.key == pygame.K_DOWN:
                    selected_level = (selected_level + 1) % 4
                elif event.key == pygame.K_RETURN:
                    difficulties = [0.8, 1.0, 1.3, 1.8]
                    difficulty = difficulties[selected_level]
                    current_state = MENU
                elif event.key == pygame.K_ESCAPE:
                    current_state = MENU

            elif current_state == PLAYING:
                if event.key == pygame.K_p:
                    current_state = MENU
                elif event.key == pygame.K_s or event.key == pygame.K_RETURN:
                    current_state = SHOP
                elif event.key == pygame.K_ESCAPE:
                    save_game()
                    current_state = MENU

            elif current_state == SHOP:
                if event.key == pygame.K_ESCAPE:
                    current_state = PLAYING
                elif event.key == pygame.K_UP:
                    selected_upgrade = (selected_upgrade - 1) % len(upgrades)
                elif event.key == pygame.K_DOWN:
                    selected_upgrade = (selected_upgrade + 1) % len(upgrades)
                elif event.key == pygame.K_RETURN:
                    if selected_upgrade < len(upgrades):
                        upgrades[selected_upgrade].apply(game_objects["player"])

            elif current_state == GAME_OVER:
                if event.key == pygame.K_UP:
                    selected_game_over_option = (selected_game_over_option - 1) % 3
                elif event.key == pygame.K_DOWN:
                    selected_game_over_option = (selected_game_over_option + 1) % 3
                elif event.key == pygame.K_RETURN:
                    if selected_game_over_option == 0:
                        reset_game()
                        current_state = PLAYING
                    elif selected_game_over_option == 1:
                        current_state = MENU
                    elif selected_game_over_option == 2:
                        running = False
    
    # Update game state
    if current_state == PLAYING:
        # Update stars
        for star in stars:
            star[1] += star[4]  # Move star down
            if star[1] > SCREEN_HEIGHT:
                star[1] = 0
                star[0] = random.randint(0, SCREEN_WIDTH)
        
        # Update player - pass game_objects to the update method
        keys = pygame.key.get_pressed()
        if game_objects["player"]:
            game_objects["player"].update(keys, current_time, game_objects)
        
        # Update aliens
        for alien in game_objects["aliens"][:]:
            if alien.update(current_time, game_objects["player"]):
                game_objects["aliens"].remove(alien)
        
        # Update bullets
        for bullet in game_objects["bullets"][:]:
            if bullet.update():
                game_objects["bullets"].remove(bullet)
        
        # Update lightning attacks
        for lightning in game_objects["lightning_attacks"][:]:
            if lightning.update():
                game_objects["lightning_attacks"].remove(lightning)
        
        # Update coins
        for coin in game_objects["coins"][:]:
            if coin.update(game_objects["player"]):
                game_objects["coins"].remove(coin)
        
        # Check collisions
        check_collisions()
        
        # Check if wave is cleared
        if not game_objects["aliens"]:
            current_wave += 1
            spawn_wave(current_wave)
        
        # Check if player is dead
        if game_objects["player"] and game_objects["player"].health <= 0:
            current_state = GAME_OVER
        
        # Auto-save
        if current_time - last_auto_save > AUTO_SAVE_INTERVAL:
            save_game()
            last_auto_save = current_time
    
    # Draw everything
    screen.fill(BLACK)
    
    # Draw stars
    for star in stars:
        brightness = star[3] + random.randint(-20, 20)
        brightness = max(50, min(255, brightness))
        color = (brightness, brightness, brightness)
        pygame.draw.circle(screen, color, (star[0], star[1]), star[2])
    
    if current_state == PLAYING:
        # Draw game objects
        for coin in game_objects["coins"]:
            coin.draw(screen)
        
        for bullet in game_objects["bullets"]:
            bullet.draw(screen)
        
        for alien in game_objects["aliens"]:
            alien.draw(screen)
        
        for lightning in game_objects["lightning_attacks"]:
            lightning.draw(screen)
        
        if game_objects["player"]:
            game_objects["player"].draw(screen)
        
        # Draw HUD
        draw_hud()
        
    elif current_state == MENU:
        draw_menu()
        
    elif current_state == SHIP_SELECT:
        draw_ship_select()
        
    elif current_state == LEVEL_SELECT:
        draw_level_select()
        
    elif current_state == SHOP:
        draw_shop()
        
    elif current_state == GAME_OVER:
        draw_game_over()
    
    # Update display
    pygame.display.flip()
    clock.tick(60)

# Clean up
pygame.quit()
sys.exit()
