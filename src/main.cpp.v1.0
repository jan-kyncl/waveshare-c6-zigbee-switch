#include <Arduino.h>
#include <Wire.h>
#include <math.h>
#include <driver/i2s_std.h>
#include <Arduino_GFX_Library.h>
#include "Zigbee.h"

// ---- Piny ----
#define IIC_SDA   8
#define IIC_SCL   7
#define LCD_CS    5
#define LCD_SCLK  0
#define LCD_SDIO0 1
#define LCD_SDIO1 2
#define LCD_SDIO2 3
#define LCD_SDIO3 4
#define LCD_W     368
#define LCD_H     448
#define TP_INT    15
#define TP_ADDR   0x38
#define XCA_ADDR  0x20

// ---- Audio piny ----
#define I2S_MCLK  19
#define I2S_BCLK  20
#define I2S_WS    22
#define I2S_DOUT  23
#define ES8311_ADDR 0x18
#define SAMPLE_RATE 44100

// ---- Zigbee ----
#define ZB_ENDPOINT 1
ZigbeeSwitch zbSwitch = ZigbeeSwitch(ZB_ENDPOINT);

// ---- Display ----
Arduino_DataBus *bus = new Arduino_ESP32QSPI(
    LCD_CS, LCD_SCLK, LCD_SDIO0, LCD_SDIO1, LCD_SDIO2, LCD_SDIO3);
Arduino_SH8601 *gfx_sh = new Arduino_SH8601(bus, -1, 0, LCD_W, LCD_H);
Arduino_GFX   *gfx     = gfx_sh;

// ---- Barvy RGB565 ----
#define C_BG     0x2104
#define C_ON     0x07E0
#define C_OFF    0xF800
#define C_DIM    0x39C7
#define C_WHITE  0xFFFF
#define C_YELLOW 0xFFE0
#define C_GRAY   0x7BEF

// ---- Stav ----
bool zb_connected = false;
bool light_on = false;

static i2s_chan_handle_t i2s_tx = NULL;
static uint8_t xca_out = 0;  // sleduje aktuální stav výstupů XCA9554

// XCA9554 — zapsat output registr
void xca_write(uint8_t val) {
    xca_out = val;
    Wire.beginTransmission(XCA_ADDR);
    Wire.write(0x01);
    Wire.write(val);
    Wire.endTransmission();
}

// XCA9554 — inicializace a zapnutí displeje
void xca_init() {
    Wire.beginTransmission(XCA_ADDR);
    Wire.write(0x03); // config: vše jako výstupy
    Wire.write(0x00);
    Wire.endTransmission();
    delay(10);
    xca_write((1 << 4) | (1 << 5)); // pin4+5 = display power ON
}

// ES8311 — zápis registru přes I2C
void es8311_write(uint8_t reg, uint8_t val) {
    Wire.beginTransmission(ES8311_ADDR);
    Wire.write(reg);
    Wire.write(val);
    Wire.endTransmission();
}

// ES8311 — čtení registru pro debug
uint8_t es8311_read(uint8_t reg) {
    Wire.beginTransmission(ES8311_ADDR);
    Wire.write(reg);
    Wire.endTransmission(false);
    Wire.requestFrom((uint8_t)ES8311_ADDR, (uint8_t)1);
    return Wire.available() ? Wire.read() : 0xFF;
}

// ES8311 — init dle oficiálního Waveshare/ESP-IDF driveru
// MCLK z GPIO19 = 256 * 44100 = 11.2896 MHz
void es8311_init() {
    Wire.beginTransmission(ES8311_ADDR);
    if (Wire.endTransmission() != 0) {
        log_e("ES8311 NOT FOUND at 0x18!");
        return;
    }
    log_i("ES8311 found");

    // Reset + power-on (0x80 je povinný power-on příkaz!)
    es8311_write(0x00, 0x1F);
    delay(20);
    es8311_write(0x00, 0x00);
    es8311_write(0x00, 0x80); // power-on — BEZ TOHOTO NEFUNGUJE

    // Clock: MCLK z pinu, 256*44100 Hz
    // Koeficienty z coeff_div[] pro {11289600, 44100}:
    //   pre_div=1, pre_multi=0, adc_osr=0x10, dac_osr=0x10,
    //   adc_div=1, dac_div=1, lrck_h=0x00, lrck_l=0xFF, bclk_div=4
    es8311_write(0x01, 0x3F); // všechny clky ON, MCLK z pinu
    es8311_write(0x02, 0x00); // (pre_div-1)<<5 | pre_multi<<3 = 0
    es8311_write(0x03, 0x10); // fs_mode<<6 | adc_osr = 0x10
    es8311_write(0x04, 0x10); // dac_osr = 0x10
    es8311_write(0x05, 0x00); // (adc_div-1)<<4 | (dac_div-1) = 0
    es8311_write(0x06, 0x03); // bclk_div-1 = 3
    es8311_write(0x07, 0x00); // lrck_h = 0
    es8311_write(0x08, 0xFF); // lrck_l = 0xFF → LRCK = MCLK/256

    // I2S slave, 16bit — (3<<2)=0x0C pro 16bit
    es8311_write(0x09, 0x0C); // SDP In
    es8311_write(0x0A, 0x0C); // SDP Out

    // Power management
    es8311_write(0x0D, 0x01); // power up analog
    es8311_write(0x0E, 0x02); // enable PGA
    es8311_write(0x12, 0x00); // power-up DAC — CHYBĚLO!
    es8311_write(0x13, 0x10); // enable HP output
    es8311_write(0x1C, 0x6A); // ADC equalizer bypass

    // DAC: unmuted, max volume
    // REG31 bits[6:5]=mute → 0x00 = unmuted! (0x60 = MUTED — předchozí chyba!)
    es8311_write(0x31, 0x00); // unmute DAC
    es8311_write(0x32, 0xFF); // DAC volume = max (0x00 = ticho!)
    es8311_write(0x37, 0x08); // bypass DAC equalizer

}

// I2S + ES8311 + PA init
void audio_init() {
    // 1. Nejdřív spustit I2S aby ES8311 dostával MCLK při svém initu
    i2s_chan_config_t chan_cfg = I2S_CHANNEL_DEFAULT_CONFIG(I2S_NUM_AUTO, I2S_ROLE_MASTER);
    chan_cfg.auto_clear = true;
    esp_err_t err = i2s_new_channel(&chan_cfg, &i2s_tx, NULL);
    log_i("i2s_new_channel: %d", err);

    i2s_std_config_t std_cfg = {
        .clk_cfg  = I2S_STD_CLK_DEFAULT_CONFIG(SAMPLE_RATE),
        .slot_cfg = I2S_STD_PHILIPS_SLOT_DEFAULT_CONFIG(I2S_DATA_BIT_WIDTH_16BIT, I2S_SLOT_MODE_STEREO),
        .gpio_cfg = {
            .mclk = (gpio_num_t)I2S_MCLK,
            .bclk = (gpio_num_t)I2S_BCLK,
            .ws   = (gpio_num_t)I2S_WS,
            .dout = (gpio_num_t)I2S_DOUT,
            .din  = I2S_GPIO_UNUSED,
        },
    };
    err = i2s_channel_init_std_mode(i2s_tx, &std_cfg);
    log_i("i2s_init_std: %d", err);
    err = i2s_channel_enable(i2s_tx);
    log_i("i2s_enable: %d", err);

    delay(50); // čas pro MCLK stabilizaci

    // 2. Teď init ES8311 (má MCLK)
    es8311_init();

    // 3. PA zesilovač — XCA9554 pin 7
    xca_write(xca_out | (1 << 7));
    delay(200);
}

// Ding zvuk — exponenciální decay, okamžitý attack, krátký (vejde se do DMA → neblokuje)
void ding(int freq, float decay = 80.0f, int dur_ms = 35, int16_t amp = 13000) {
    if (!i2s_tx) return;
    const int n  = SAMPLE_RATE * dur_ms / 1000;
    int16_t *buf = (int16_t*)malloc(n * 4);
    if (!buf) return;
    float phase = 0.0f;
    for (int i = 0; i < n; i++) {
        phase += 2.0f * M_PI * freq / SAMPLE_RATE;
        float env = expf(-decay * (float)i / SAMPLE_RATE);
        int16_t s = (int16_t)(amp * env * sinf(phase));
        buf[i*2]   = s;
        buf[i*2+1] = s;
    }
    size_t written;
    i2s_channel_write(i2s_tx, buf, n * 4, &written, pdMS_TO_TICKS(100));
    free(buf);
}

// FT3168 — čtení prvního dotyku (jen pokud INT pin signalizuje dotyk)
bool touch_read(int16_t *x, int16_t *y) {
    if (digitalRead(TP_INT) == HIGH) return false;
    Wire.beginTransmission(TP_ADDR);
    Wire.write(0x02); // TD_STATUS
    if (Wire.endTransmission(false) != 0) return false;
    Wire.requestFrom((uint8_t)TP_ADDR, (uint8_t)6);
    if (Wire.available() < 6) return false;
    uint8_t td = Wire.read() & 0x0F;
    if (td == 0) { for (int i = 0; i < 5; i++) Wire.read(); return false; }
    uint8_t xh = Wire.read(), xl = Wire.read();
    uint8_t yh = Wire.read(), yl = Wire.read();
    Wire.read(); // weight
    *x = ((xh & 0x0F) << 8) | xl;
    *y = ((yh & 0x0F) << 8) | yl;
    return true;
}

// Vykreslení tlačítka s textem uprostřed
void draw_btn(int16_t x, int16_t y, int16_t w, int16_t h,
              uint16_t color, const char *label, uint8_t sz) {
    gfx->fillRoundRect(x, y, w, h, 18, color);
    gfx->setTextSize(sz);
    gfx->setTextColor(C_WHITE);
    int16_t tw = strlen(label) * 6 * sz;
    int16_t th = 8 * sz;
    gfx->setCursor(x + (w - tw) / 2, y + (h - th) / 2);
    gfx->print(label);
}

void draw_ui() {
    gfx->fillScreen(C_BG);

    gfx->setTextSize(2);
    gfx->setTextColor(C_YELLOW);
    gfx->setCursor(55, 18);
    gfx->print("Zigbee Button");

    gfx->setTextSize(2);
    if (zb_connected) {
        gfx->setTextColor(C_ON);
        gfx->setCursor(20, 46);
        gfx->print("Zigbee: OK        ");
    } else {
        gfx->setTextColor(C_OFF);
        gfx->setCursor(20, 46);
        gfx->print("Zigbee: parovani..");
    }

    uint16_t on_col  = light_on  ? C_ON  : C_DIM;
    uint16_t off_col = !light_on ? C_OFF : C_DIM;
    draw_btn(20,  75, 328, 150, on_col,  "ZAP",      6);
    draw_btn(20, 240, 328, 150, off_col, "VYP",      6);
    draw_btn(20, 405, 328,  32, C_GRAY,  "PREPNOUT", 2);
}

void setup() {
    Serial.begin(115200);
    Serial.println("Boot...");

    Wire.begin(IIC_SDA, IIC_SCL);
    delay(100);

    xca_init();
    delay(500);

    if (!gfx->begin()) Serial.println("Display FAIL");
    gfx->fillScreen(0x0000);
    gfx_sh->setBrightness(200);

    pinMode(TP_INT, INPUT_PULLUP);

    audio_init();

    draw_ui();

    // Krátké pipnutí po bootu
    ding(880, 40.0f, 60);   // boot ding

    zbSwitch.setManufacturerAndModel("Waveshare", "C6-Touch-Button");
    Zigbee.addEndpoint(&zbSwitch);
    if (!Zigbee.begin()) Serial.println("Zigbee FAIL");

    Serial.println("Setup OK");
}

unsigned long last_action = 0;
bool was_touching = false;

void loop() {
    int16_t tx, ty;
    bool touching = touch_read(&tx, &ty);

    if (touching && !was_touching && (millis() - last_action > 350)) {
        last_action = millis();
        Serial.printf("Touch x=%d y=%d\n", tx, ty);

        bool changed = false;

        if (ty >= 75 && ty < 225) {
            if (!light_on) { light_on = true; changed = true; zbSwitch.lightOn(); }
        } else if (ty >= 240 && ty < 390) {
            if (light_on) { light_on = false; changed = true; zbSwitch.lightOff(); }
        } else if (ty >= 405 && ty < 437) {
            light_on = !light_on; changed = true; zbSwitch.lightToggle();
        }

        if (changed) draw_ui();  // displej first — okamžitá odezva

        if (ty >= 75 && ty < 225)        ding(1200, 70.0f, 40);  // vyšší ding = ZAP
        else if (ty >= 240 && ty < 390)  ding(700,  70.0f, 40);  // nižší ding = VYP
        else if (ty >= 405 && ty < 437)  ding(950,  90.0f, 30);  // krátký klik
    }
    was_touching = touching;

    bool now_zb = Zigbee.connected();
    if (now_zb != zb_connected) {
        zb_connected = now_zb;
        draw_ui();
    }

    delay(10);
}
