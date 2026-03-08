# 🌻 Sunflower Land (SFL) - Hướng Dẫn Toàn Diện
> 🔄 Cập nhật lần cuối: **09/03/2026**
> **Sunflower Land** là game nông trại Web3 trên mạng Polygon, nơi người chơi trồng trọt, chăn nuôi, câu cá, chế tạo, giao dịch NFT và tham gia kinh tế phi tập trung. Với hơn 600,000+ farm được tạo ra.

## 📌 Link Quan Trọng

| Mục | Link |
|---|---|
| 🎮 Chơi game | [sunflower-land.com/play](https://sunflower-land.com/play/) |
| 📊 Công cụ cộng đồng | [sfl.world](https://sfl.world/) |
| 📖 Wiki | [wiki.sfl.world](https://wiki.sfl.world/en/home) |
| 📚 Docs chính thức | [docs.sunflower-land.com](https://docs.sunflower-land.com/) |
| 💬 Discord | [discord.gg/sunflowerland](https://discord.gg/sunflowerland) |
| � Telegram | [t.me/sfl_world](https://t.me/sfl_world) |
| �🐙 Github | [github.com/sunflower-land](https://github.com/sunflower-land/sunflower-land) |
| 🐦 Twitter | [@0xsunflowerland](https://twitter.com/0xsunflowerland) |

---

## 📁 Cấu Trúc Thư Mục Tài Liệu (20 thư mục / 23 files)

```
sfl/
├── README.md                                              ← Bạn đang ở đây
│
├── 01 - Bắt Đầu (Getting Started)/
│   ├── Tổng Quan Game (Overview).md                       # Giới thiệu game & cách bắt đầu
│   └── Lộ Trình Người Chơi (Player Roadmap).md            # Lộ trình từ newbie → pro
│
├── 02 - Hệ Thống Đảo (Islands)/
│   └── Các Đảo Và Prestige (Islands & Prestige).md        # 5 đảo: Basic → Swamp
│
├── 03 - Trồng Trọt (Farming)/
│   ├── Cây Trồng (Crops).md                               # Hệ thống cây trồng & mùa vụ
│   ├── Trái Cây (Fruits).md                               # Hệ thống trái cây
│   ├── Ủ Phân (Composters).md                             # Compost Bin, Turbo, Premium
│   └── Nhà Kính Và Máy Trồng (Greenhouse & Crop Machine).md
│
├── 04 - Nấu Ăn (Cooking)/
│   └── Nấu Ăn (Cooking).md                               # 5 buildings & công thức
│
├── 05 - Khai Thác (Mining & Gathering)/
│   └── Khai Thác Mỏ Và Chặt Cây (Mining & Trees).md      # Stone → Crimstone + Wood
│
├── 06 - Câu Cá (Fishing)/
│   └── Câu Cá (Fishing).md                               # Rod, Bait, Chum, Marine Marvels
│
├── 07 - Chăn Nuôi (Animals)/
│   └── Động Vật (Animals).md                              # Gà, Cừu, Bò & sản phẩm
│
├── 08 - Hoa Và Mật Ong (Flowers & Honey)/
│   └── Hoa Và Mật Ong (Flowers & Honey).md               # Lai giống hoa, Tổ Ong
│
├── 09 - Chế Tạo (Crafting)/
│   └── Chế Tạo (Crafting).md                             # Crafting Box, Workbench, Tools
│
├── 10 - Giao Hàng (Deliveries)/
│   └── Giao Hàng (Deliveries).md                         # Nhiệm vụ giao hàng cho NPC
│
├── 11 - Kỹ Năng (Skills)/
│   └── Kỹ Năng (Skills).md                               # 11 nhóm kỹ năng, 3 cấp bậc
│
├── 12 - Mùa Và Thời Tiết (Seasons & Weather)/
│   └── Mùa Và Thời Tiết (Seasons & Weather).md           # 4 mùa, lịch, sự kiện thời tiết
│
├── 13 - Phe Phái (Factions)/
│   └── Phe Phái (Factions).md                             # 4 phe phái & hoạt động
│
├── 14 - Thú Cưng (Pets)/
│   └── Thú Cưng (Pets).md                                # Farm Pets & NFT Pets
│
├── 15 - Chợ Giao Dịch (Marketplace)/
│   └── Chợ Và NFT (Marketplace & NFT).md                 # P2P Trading, NFT, Sàn ngoài
│
├── 16 - Cuộc Đua Chapter (Chapter Race)/
│   └── Cuộc Đua Chapter (Chapter Race).md                 # Chores, Auctions, Megastore
│
├── 17 - Kinh Tế Game (Tokenomics)/
│   └── Token SFL (SFL Token).md                           # SFL, Gems, Coins, FLOWER
│
├── 18 - Khác (Others)/
│   └── Các Hệ Thống Khác (Others).md                     # Đào Kho Báu, Rương, Minigames
│
├── 19 - Công Cụ Hỗ Trợ (Tools & Resources)/
│   ├── Tổng Hợp Công Cụ (All Tools & Resources).md       # Toàn bộ tools trên sfl.world
│   └── Bảng Giá Và Thống Kê (Prices & Statistics).md     # Giá tài nguyên, XP, thống kê
│
└── 20 - Video Hướng Dẫn (Video Guides)/
    └── Video DIF GameFi (DIF GameFi Videos).md            # 27 video hướng dẫn tiếng Việt
```

---

## 🗺️ Tổng Quan Cơ Chế Game

### Giai đoạn Sớm (Early Game) 🌻 Level 1-10
| Cơ chế | Mô tả |
|--------|-------|
| 🌾 Cây Trồng & Trái Cây (Crops & Fruits) | Mua hạt giống, trồng & thu hoạch để kiếm Coins |
| 🔨 Công Cụ & Thu Thập (Tools & Gathering) | Chế tạo công cụ dùng 1 lần để lấy tài nguyên |
| 🍳 Nấu Ăn & Lên Level (Cooking & Leveling) | Nấu ăn → cho Bumpkin ăn → lên level |
| 🌤️ Mùa (Seasons) | Mỗi 7 ngày đổi mùa, mang theo cây trồng & cá mới |
| 🏗️ Mở Rộng (Expanding) | Mở rộng đảo để mở khoá thêm tài nguyên |

### Giai đoạn Giữa (Mid Game) 🐮 Level 10-30
| Cơ chế | Mô tả |
|--------|-------|
| 🎣 Câu Cá (Fishing) | Ủ phân tạo mồi, câu cá, bắt Marine Marvels |
| 🐔 Chăn Nuôi (Animals) | Nuôi gà, cừu, bò để lấy trứng, sữa, len |
| 🔨 Chế Tạo (Crafting) | Chế tạo vật phẩm cho farming, trading & quests |
| 🌸 Hoa & Mật Ong (Flowers & Honey) | Lai giống hoa, thu hoạch mật ong |
| 📦 Giao Hàng (Deliveries) | Giao items cho NPC → nhận Coins, Tickets, FLOWER |

### Giai đoạn Cuối (Late Game) 🔥 Level 30+
| Cơ chế | Mô tả |
|--------|-------|
| 🛢️ Dầu (Oil) | Khai thác dầu ở Desert cho Máy Trồng & Nhà Kính |
| 💎 Obsidian | Thu thập từ Hố Dung Nham (Lava Pits) ở Volcano |
| 🐾 Thú Cưng (Pets) | Thu thập & nuôi thú cưng, dùng cho Đền Thờ (Shrines) |
| ⛏️ Đào Kho Báu (Digging) | Khám phá bãi biển, giải đố, tìm kho báu |
| ⚔️ Phe Phái (Factions) | Gia nhập 1 trong 4 phe phái, thi đấu hàng tuần |
| 🏆 Cuộc Đua Chapter (Chapter Race) | Cạnh tranh mỗi 3 tháng, kiếm NFTs & phần thưởng |
| 🛒 Chợ Giao Dịch (Marketplace) | Mua bán P2P, giao dịch NFT |

---

## 💰 Tiền Tệ Trong Game

| Loại | Ký hiệu | Mô tả |
|------|---------|-------|
| 💰 **Đồng Tiền (Coins)** | Coins | Tiền chính - kiếm từ bán crops, deliveries |
| 💎 **Đá Quý (Gems)** | Gems | Tiền premium - mua reels câu cá, items đặc biệt |
| 🌻 **Token SFL** | SFL | Token blockchain Polygon - có giá trị thực |
| 🌸 **FLOWER** | FLW | Token cho hệ sinh thái hoa & thú cưng |

--- 
