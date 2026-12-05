# STM32F446RE ile zamanlayıcı tetiklemeli ADC ve DMA

Bu projede potansiyometrenin gerilimini NUCLEO-F446RE kartıyla ölçüyorum. TIM2 her 1 ms’de bir ADC1’i tetikliyor. DMA, ölçümleri RAM’deki 256 elemanlı bir diziye aktarıyor. İşlemci her 128 yeni örneğin ortalamasını alıp sonucu milivolta çeviriyor.

## Donanım bağlantısı

Bağlantıları kartın USB kablosu çıkarılmışken yapın.

| Potansiyometre ucu | NUCLEO-F446RE bağlantısı |
|---|---|
| Bir dış uç | 3V3 |
| Orta uç (hareketli kontak) | A0 / PA0 / ADC1_IN0 |
| Diğer dış uç | GND |

## Ölçüm nasıl çalışıyor?

1. **TIM2** her 1 ms’de bir güncelleme olayı üretir. Bu olay, `TRGO` üzerinden kartın içinde ADC1’e iletilir.
2. **ADC1** her tetikte PA0 gerilimini bir kez ölçer. 12 bitlik ölçüm sonucu 0–4095 arasındadır.
3. **DMA2 Stream 0** her sonucu `adc_buffer[256]` dizisindeki bir sonraki konuma yazar. `Circular` modunda dizi dolunca yazma işlemi başa döner.
4. **İşlemci** yarım aktarım callback’inde `adc_buffer[0..127]`, tam aktarım callback’inde `adc_buffer[128..255]` için ortalama hesaplar. Böylece DMA dizinin bir yarısını doldururken işlemci tamamlanan yarıyı okur.

1 kHz örnekleme hızında her **128 ms**’de yeni bir ortalama elde edilir. Ardışık iki tam aktarım arasında beklenen süre **256 ms**’dir. Gerilim hesabında ADC referansı yaklaşık 3300 mV kabul edilir:

```c
pot_mV = ((uint32_t)adc_average * 3300U) / 4095U;
```

## CubeMX yapılandırması

| Bileşen | Ayar |
|---|---|
| TIM2 | Internal Clock, 1 kHz güncelleme frekansı, TRGO = Update Event |
| ADC1 | IN0, 12 bit, harici tetik = TIM2 TRGO, yükselen kenar |
| ADC dönüşümü | Continuous Conversion Mode kapalı, DMA Continuous Requests açık |
| DMA2 Stream 0 | Peripheral to Memory, Circular, veri genişliği iki tarafta Half Word |
| DMA adresleme | Bellek adresi artar, ADC veri yazmacının adresi sabit kalır |
| NVIC | DMA2 Stream 0 global interrupt etkin |

Başlatma sırasında önce `HAL_ADC_Start_DMA()`, ardından `HAL_TIM_Base_Start()` çağrılır. Böylece ilk zamanlayıcı tetiği geldiğinde ADC ve DMA hazırdır.

## Kartta çalıştırma ve doğrulama

Projeyi STM32CubeIDE’ye içe aktarın, NUCLEO-F446RE kartını USB üzerinden bağlayın ve Debug oturumunu başlatın. Program `main()` girişinde durursa **F8 (Resume)** ile devam edin. **Live Expressions** penceresinde şu değişkenleri izleyin:

| Değişken | Beklenen davranış |
|---|---|
| `pot_mV` | Potansiyometre çevrildiğinde yaklaşık 0–3300 mV arasında değişir. |
| `adc_average` | Son tamamlanan 128 örneğin ortalamasını gösterir. |
| `half_count` ve `full_count` | Potansiyometre sabitken de artar. |
| `dma_period_ms` | İkinci tam aktarımdan itibaren yaklaşık 256 ms gösterir. |

## Geliştirme sırasında çözdüğüm hata

İlk denemede `full_count` sıfırda kalıyor, DMA’nın kalan aktarım sayısı (`NDTR`) 256’dan düşmüyordu. `TIM2_CR1` içindeki `CEN` bitini okuyarak zamanlayıcının etkin olduğunu gördüm. Ardından `TIM2_CR2` içindeki `MMS` alanını kontrol ettim. Değer `0` idi: tetik çıkışı **Reset** olarak ayarlanmıştı.

CubeMX’te **TIM2 → Trigger Output (TRGO) → Trigger Event Selection** alanını **Update Event** olarak değiştirdim. Böylece her zamanlayıcı periyodunun sonunda ADC’ye tetik gitmeye ve ölçümler DMA ile belleğe aktarılmaya başladı.
