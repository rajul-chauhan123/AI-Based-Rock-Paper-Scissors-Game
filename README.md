import cv2
import mediapipe as mp
import time
import random

mp_hands = mp.solutions.hands
hands = mp_hands.Hands(max_num_hands=1, min_detection_confidence=0.7)
mp_draw = mp.solutions.drawing_utils

cap = cv2.VideoCapture(0)

def get_finger_status(hand_landmarks):
    finger_tips = [8, 12, 16, 20]
    thumb_tip = 4
    fingers = []

    if hand_landmarks.landmark[thumb_tip].x < hand_landmarks.landmark[thumb_tip - 2].x:
        fingers.append(1)
    else:
        fingers.append(0)

    for tip in finger_tips:
        if hand_landmarks.landmark[tip].y < hand_landmarks.landmark[tip - 2].y:
            fingers.append(1)
        else:
            fingers.append(0)

    return fingers

def get_move(fingers):
    if fingers == [0, 0, 0, 0, 0]:
        return "Rock"
    elif fingers == [1, 1, 1, 1, 1]:
        return "Paper"
    elif fingers == [0, 1, 1, 0, 0]:
        return "Scissors"
    else:
        return "Unknown"

choices = ["Rock", "Paper", "Scissors"]
prev_player_move = ""
prev_computer_move = ""
prev_time = 0
result_text = ""

while True:
    success, img = cap.read()
    img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    result = hands.process(img_rgb)

    if result.multi_hand_landmarks:
        for hand_landmarks in result.multi_hand_landmarks:
            mp_draw.draw_landmarks(img, hand_landmarks, mp_hands.HAND_CONNECTIONS)

            fingers = get_finger_status(hand_landmarks)
            move = get_move(fingers)

            if time.time() - prev_time > 2:
                prev_player_move = move
                prev_computer_move = random.choice(choices)
                prev_time = time.time()

                if prev_player_move == prev_computer_move:
                    result_text = "Draw!"
                elif (prev_player_move == "Rock" and prev_computer_move == "Scissors") or \
                     (prev_player_move == "Paper" and prev_computer_move == "Rock") or \
                     (prev_player_move == "Scissors" and prev_computer_move == "Paper"):
                    result_text = "You Win!"
                elif prev_player_move in ["Rock", "Paper", "Scissors"]:
                    result_text = "Computer Wins!"
                else:
                    result_text = "Waiting..."

    cv2.putText(img, f"Your Move: {prev_player_move}", (10, 70), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 3)
    cv2.putText(img, f"Computer: {prev_computer_move}", (10, 120), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 3)
    cv2.putText(img, f"Result: {result_text}", (10, 170), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 3)

    cv2.imshow("Rock Paper Scissors - Hand Gesture", img)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
