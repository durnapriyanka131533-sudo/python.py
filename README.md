# python.py
from flask import Flask, render_template, request
import re

app = Flask(__name__)

def detect_offer(text):
    suspicious_words = ["free", "hurry", "limited", "urgent", "100%", "guaranteed", "click now", "only today"]

    text_lower = text.lower()

    # Check suspicious keywords
    for word in suspicious_words:
        if word in text_lower:
            return "⚠ Suspicious / Fake Offer (Scam Keywords Detected)"

    # Check discount percentage
    discount = re.findall(r'\d+%', text)

    for d in discount:
        percent = int(d.replace("%",""))
        if percent >= 70:
            return "⚠ Suspicious Offer (Unrealistic Discount)"

    return "✅ Genuine Offer"

@app.route("/", methods=["GET","POST"])
def home():
    result = ""

    if request.method == "POST":
        offer_text = request.form["offer"]
        result = detect_offer(offer_text)

    return render_template("index.html", result=result)

if __name__ == "__main__":
    app.run(debug=True)
