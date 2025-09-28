# my-app-delivery-
fresh and fast delivery service
import React, { useState } from "react";

const data = {
  eCommerce: {
    groceries: Array(10).fill({}),
    milk: Array(10).fill({}),
    meat: Array(10).fill({}),
    fruits: Array(10).fill({}),
    vegetables: Array(10).fill({}),
    flowers: Array(10).fill({}),
    others: Array(10).fill({}),
  },
  food: {
    biriyani: Array(10).fill({}),
    iceCream: Array(10).fill({}),
    pizzaBurger: Array(10).fill({}),
    drinks: Array(10).fill({}),
    others: Array(10).fill({}),
  },
  pharmacy: {
    medicines: Array(10).fill({}),
    healthProducts: Array(10).fill({}),
    supplements: Array(10).fill({}),
    others: Array(10).fill({}),
  },
  others: {
    service1: Array(10).fill({}),
    service2: Array(10).fill({}),
    service3: Array(10).fill({}),
    others: Array(10).fill({}),
  },
};

function App() {
  const [category, setCategory] = useState("eCommerce");
  const [subcategory, setSubcategory] = useState("groceries");

  const [orders, setOrders] = useState(
    Object.keys(data).reduce((accCat, cat) => {
      accCat[cat] = {};
      Object.keys(data[cat]).forEach(
        (subcat) => (accCat[cat][subcat] = Array(10).fill({ name: "", mobile: "", orderDetails: "", deliveryAddress: "" }))
      );
      return accCat;
    }, {})
  );

  const [currentEntry, setCurrentEntry] = useState(0);

  const handleCategoryChange = (cat) => {
    setCategory(cat);
    setSubcategory(Object.keys(data[cat])[0]);
    setCurrentEntry(0);
  };

  const handleSubcategoryChange = (subcat) => {
    setSubcategory(subcat);
    setCurrentEntry(0);
  };

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setOrders((prevOrders) => {
      const newOrders = { ...prevOrders };
      newOrders[category][subcategory][currentEntry][name] = value;
      return newOrders;
    });
  };

  const openWhatsApp = () => {
    const order = orders[category][subcategory][currentEntry];
    if (!order.name || !order.mobile || !order.deliveryAddress) {
      alert("Please fill Name, Mobile, and Delivery Address.");
      return;
    }
    const message = `Order Details:
Category: ${category}
Subcategory: ${subcategory}
Name: ${order.name}
Mobile: ${order.mobile}
Order Details: ${order.orderDetails}
Delivery Address: ${order.deliveryAddress}`;

    const whatsappURL = `https://wa.me/918977143043?text=${encodeURIComponent(message)}`;
    window.open(whatsappURL, "_blank");
  };

  const openGoogleMaps = () => {
    window.open("https://www.google.com/maps", "_blank");
  };

  const openCamera = () => {
    const constraints = { video: true };
    navigator.mediaDevices
      .getUserMedia(constraints)
      .then((stream) => {
        const videoWindow = window.open("", "", "width=640,height=480");
        const videoElem = videoWindow.document.createElement("video");
        videoElem.autoplay = true;
        videoElem.srcObject = stream;
        videoWindow.document.body.appendChild(videoElem);
      })
      .catch(() => alert("Camera access denied or not available."));
  };

  return (
    <div style={{ fontFamily: "Arial, sans-serif", padding: 20, backgroundColor: "#e6f2ff" }}>
      <h1>JKS Group Multi-service Platform</h1>

      <div>
        {Object.keys(data).map((cat) => (
          <button
            key={cat}
            onClick={() => handleCategoryChange(cat)}
            style={{ marginRight: 10, backgroundColor: category === cat ? "#3399ff" : "white" }}
          >
            {cat.toUpperCase()}
          </button>
        ))}
      </div>

      <div style={{ marginTop: 15 }}>
        {Object.keys(data[category]).map((subcat) => (
          <button
            key={subcat}
            onClick={() => handleSubcategoryChange(subcat)}
            style={{ marginRight: 10, backgroundColor: subcategory === subcat ? "#3399ff" : "white" }}
          >
            {subcat.toUpperCase()}
          </button>
        ))}
      </div>

      <div style={{ marginTop: 20, border: "1px solid gray", padding: 10, backgroundColor: "white", maxWidth: 400 }}>
        <h3>
          {subcategory.toUpperCase()} Order {currentEntry + 1} of 10
        </h3>

        <input
          type="text"
          placeholder="Name"
          name="name"
          value={orders[category][subcategory][currentEntry].name}
          onChange={handleInputChange}
          style={{ width: "100%", marginBottom: 10 }}
        />
        <input
          type="text"
          placeholder="Mobile"
          name="mobile"
          value={orders[category][subcategory][currentEntry].mobile}
          onChange={handleInputChange}
          style={{ width: "100%", marginBottom: 10 }}
        />
        <input
          type="text"
          placeholder="Order Details"
          name="orderDetails"
          value={orders[category][subcategory][currentEntry].orderDetails}
          onChange={handleInputChange}
          style={{ width: "100%", marginBottom: 10 }}
        />
        <input
          type="text"
          placeholder="Delivery Address"
          name="deliveryAddress"
          value={orders[category][subcategory][currentEntry].deliveryAddress}
          onChange={handleInputChange}
          style={{ width: "100%", marginBottom: 10 }}
        />

        <button onClick={openWhatsApp} style={{ backgroundColor: "#3399ff", color: "white", width: "100%", marginBottom: 10 }}>
          Place Order via WhatsApp
        </button>

        <div>
          <button
            onClick={() => setCurrentEntry((prev) => (prev > 0 ? prev - 1 : prev))}
            disabled={currentEntry === 0}
            style={{ marginRight: 10 }}
          >
            Previous
          </button>
          <button onClick={() => setCurrentEntry((prev) => (prev < 9 ? prev + 1 : prev))} disabled={currentEntry === 9}>
            Next
          </button>
        </div>
      </div>

      <div style={{ marginTop: 20 }}>
        <button onClick={openCamera} style={{ marginRight: 10 }}>
          Open Camera
        </button>
        <button onClick={openGoogleMaps}>Open Google Maps</button>
      </div>
    </div>
  );
}

export default App;
