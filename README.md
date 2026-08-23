import streamlit as st
import pandas as pd

st.title("Daily Accountability Tracker 🚀")
st.write("Goal: Reading at least 2 hours. Don't forget to push each other to study!")

# Create two columns for the two users
col1, col2 = st.columns(2)

with col1:
    st.header("My Schedule")
    my_tasks = [
        st.checkbox("Wake up (5:30-7:30)"),
        st.checkbox("M. study (8:00-10:10)"),
        st.checkbox("Class & Lunch (10:30-2:00)")
    ]
    my_score = sum(my_tasks) / len(my_tasks) * 100

with col2:
    st.header("Friend's Schedule")
    friend_tasks = [
        st.checkbox("Tuition TOGETHER (2:50-4:50)"),
        st.checkbox("Sleep || skill / assignment (5:00-7:00)"),
        st.checkbox("Study (7:30-11:30)")
    ]
    friend_score = sum(friend_tasks) / len(friend_tasks) * 100

st.divider()

# Analysis Section
st.header("Today's Results")
chart_data = pd.DataFrame({
    "User": ["Me", "Friend"],
    "Completion %": [my_score, friend_score]
})

st.bar_chart(chart_data, x="User", y="Completion %")

if my_score == 100 and friend_score == 100:
    st.success("You both crushed it today! Great job pushing each other.")
elif my_score > friend_score:
    st.info("You won today! Make sure to motivate your friend for tomorrow.")
elif friend_score > my_score:
    st.info("Your friend pulled ahead! Time to catch up.")
else:
    st.warning("Keep pushing! Get those tasks done.")