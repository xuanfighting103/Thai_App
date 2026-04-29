import streamlit as st

# --- 網頁配置 ---
st.set_page_config(page_title="泰語聽力與發音訓練", layout="centered")

# --- 自定義 CSS (美化介面) ---
st.markdown("""
    <style>
    .stApp { background-color: #f8f9fa; }
    .main-title { color: #1E3A8A; text-align: center; font-weight: bold; margin-bottom: 30px; }
    .explanation-box { padding: 15px; border-radius: 10px; background-color: #ffffff; border-left: 5px solid #10B981; margin-bottom: 20px; }
    .quiz-box { padding: 20px; border-radius: 10px; background-color: #ffffff; border-top: 5px solid #F59E0B; margin-top: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
    </style>
""", unsafe_allow_html=True)

st.markdown("<h1 class='main-title'>🇹🇭 泰語聽力與發音訓練</h1>", unsafe_allow_html=True)
st.write("本系統協助您透過聽力測驗與聲調解析，辨識容易混淆的泰語相似音。")

st.divider()

# --- 區塊 1：發音與聲調說明 ---
st.header("📊 發音與聲調說明")
st.write("請點擊下方頁籤，查看各組易混淆單字的發音要領與聲調差異。")

tab1, tab2, tab3, tab4 = st.tabs(["ใบ / ไป", "บ้า / ป้ะ", "ดี / ตี", "เดา / ดาว / เตา"])

with tab1:
    st.markdown("<div class='explanation-box'>", unsafe_allow_html=True)
    st.subheader("1. 濁音 [b] vs 清音不送氣 [p]")
    col_a, col_b = st.columns(2)
    with col_a:
        st.code("ใบ (bai) - 葉子/量詞", language="")
        st.write("💡 **說明**：中聲調 (Mid Tone)。子音 บ 聲帶需震動 (濁音)。")
    with col_b:
        st.code("ไป (pai) - 去", language="")
        st.write("💡 **說明**：中聲調 (Mid Tone)。子音 ป 聲帶不震動，發音像注音的「ㄅ」。")
    st.image("https://via.placeholder.com/600x200.png?text=Tone+Graph:+Mid+Tone", caption="聲調示意圖：兩者皆為平直的中聲調")
    st.markdown("</div>", unsafe_allow_html=True)

with tab2:
    st.markdown("<div class='explanation-box'>", unsafe_allow_html=True)
    st.subheader("2. 聲調與長短音綜合比較")
    col_a, col_b = st.columns(2)
    with col_a:
        st.code("บ้า (baa) - 瘋狂", language="")
        st.write("💡 **說明**：降聲調 (Falling Tone)。長母音，發音時音高從高處落下。")
    with col_b:
        st.code("ป้ะ (pa) - 語氣助詞 (吧/嗎)", language="")
        st.write("💡 **說明**：高聲調 (High Tone)。短母音，發音短促且音調上揚。")
    st.image("https://via.placeholder.com/600x200.png?text=Tone+Graph:+Falling+vs+High", caption="聲調示意圖：บ้า 為降調，ป้ะ 為高調且急促")
    st.markdown("</div>", unsafe_allow_html=True)

with tab3:
    st.markdown("<div class='explanation-box'>", unsafe_allow_html=True)
    st.subheader("3. 濁音 [d] vs 清音不送氣 [t]")
    col_a, col_b = st.columns(2)
    with col_a:
        st.code("ดี (dii) - 好", language="")
        st.write("💡 **說明**：中聲調 (Mid Tone)。子音 ด 聲帶需震動 (濁音)。")
    with col_b:
        st.code("ตี (tii) - 打", language="")
        st.write("💡 **說明**：中聲調 (Mid Tone)。子音 ต 聲帶不震動，發音像注音的「ㄉ」。")
    st.image("https://via.placeholder.com/600x200.png?text=Tone+Graph:+Mid+Tone", caption="聲調示意圖：兩者皆為平直的中聲調")
    st.markdown("</div>", unsafe_allow_html=True)

with tab4:
    st.markdown("<div class='explanation-box'>", unsafe_allow_html=True)
    st.subheader("4. 長短母音與子音綜合比較")
    col_a, col_b, col_c = st.columns(3)
    with col_a:
        st.code("เดา (dao) - 猜測", language="")
        st.write("💡 **說明**：中聲調。濁音 ด 加上短促的 au 母音。")
    with col_b:
        st.code("ดาว (daao) - 星星", language="")
        st.write("💡 **說明**：中聲調。濁音 ด 加上拉長的 aao 母音。")
    with col_c:
        st.code("เตา (tao) - 爐子", language="")
        st.write("💡 **說明**：中聲調。清音 ต 加上短促的 au 母音。")
    st.image("https://via.placeholder.com/600x200.png?text=Tone+Graph:+Mid+Tone+(Short+vs+Long)", caption="聲調示意圖：皆為中聲調，注意母音長度對比")
    st.markdown("</div>", unsafe_allow_html=True)

st.divider()

# --- 區塊 2：聽力測驗 ---
st.header("🎧 聽力測驗")
st.write("請播放以下音檔，並選出您聽到的單字。")

# 使用 form 來包裝測驗題，讓使用者作答完再一次提交
with st.form("listening_quiz"):
    st.markdown("<div class='quiz-box'>", unsafe_allow_html=True)
    
    st.subheader("第一題")
    # st.audio("path_to_audio_bai.mp3") # 請將此處替換為實際的音檔路徑
    st.info("🎵 [模擬音檔播放區：在此替換您的音檔路徑]")
    q1 = st.radio("請問您聽到的是哪一個字？", ["請選擇...", "ใบ (bai)", "ไป (pai)"], key="q1")
    
    st.subheader("第二題")
    # st.audio("path_to_audio_daao.mp3")
    st.info("🎵 [模擬音檔播放區：在此替換您的音檔路徑]")
    q2 = st.radio("請問您聽到的是哪一個字？", ["請選擇...", "เดา (dao)", "ดาว (daao)", "เตา (tao)"], key="q2")
    
    st.markdown("</div>", unsafe_allow_html=True)
    
    # 提交按鈕
    submitted = st.form_submit_button("送出答案")
    
    if submitted:
        # 第一題反饋
        if q1 == "ใบ (bai)":
            st.success("✅ 第一題答對了！您成功辨識出了濁音 บ。")
        elif q1 == "去選擇...":
            st.warning("⚠️ 請記得回答第一題喔！")
        else:
            st.error("❌ 第一題答錯了。正確答案應為 ใบ (bai)，您聽到的字聲帶有震動。")
            
        # 第二題反饋
        if q2 == "ดาว (daao)":
            st.success("✅ 第二題答對了！您聽出了長母音的特徵。")
        elif q2 == "請選擇...":
            st.warning("⚠️ 請記得回答第二題喔！")
        else:
            st.error("❌ 第二題答錯了。正確答案應為 ดาว (daao)，因為母音有明顯拉長。")
