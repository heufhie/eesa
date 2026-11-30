/* ==========================================================================
   Eesa Karim's Blooket GUI  —  console build
   Paste into DevTools console on blooket. Rebuilt from the v2.2 tree.
   ========================================================================== */
(async () => {
  "use strict";

  const BRAND     = "Eesa Karim";
  const GUI_ID    = "EesaGUI";
  const STORE_KEY = "EesaGUISettings";
  const HIDE_DEF  = { ctrl: true, key: "e" };
  const CLOSE_DEF = { ctrl: true, key: "x" };

  /* ---------------------------------------------------------------------
     1. report-beacon block. single install, guarded, restorable.
        the old code did window.fetch.call = fn and read arguments[1]
        without checking it existed -> TypeError on fetch(url).
     --------------------------------------------------------------------- */
  if (!window.__eesaFetchPatched) {
    const nativeFetch = window.fetch.bind(window);
    window.__eesaNativeFetch = nativeFetch;
    window.fetch = function (input, init) {
      let url = "";
      try {
        url = typeof input === "string" ? input : (input && input.url) || "";
      } catch (_) { url = ""; }
      if (url.indexOf("s.blooket.com/rc") !== -1) {
        if (window.__eesaLog) window.__eesaLog("blocked report beacon");
        return Promise.resolve(new Response(null, { status: 204 }));
      }
      return nativeFetch(input, init);
    };
    window.__eesaFetchPatched = true;
  }

  /* old anti-freeze shim, kept but scoped so it cannot nuke page timers */
  try {
    if (document.querySelector("script[src*='bfs/index.js']") && !window.clearId) {
      const frame = document.createElement("iframe");
      document.body.appendChild(frame);
      window.clearId = window.setInterval(() => {}, 0);
      for (let i = 0; i < 5000; i++) {
        try { frame.contentWindow.clearInterval.call(window, i); } catch (_) { break; }
      }
      frame.remove();
    }
  } catch (_) {}

  /* ---------------------------------------------------------------------
     2. dom helpers
     --------------------------------------------------------------------- */
  const el = (tag, props = {}, ...kids) => {
    const node = document.createElement(tag);
    if (props.style && typeof props.style === "object") {
      node.style.cssText = Object.entries(props.style)
        .map(([k, v]) => k.replace(/[A-Z]/g, (m) => "-" + m.toLowerCase()) + ": " + v + ";")
        .join(" ");
      delete props.style;
    }
    for (const k in props) node[k] = props[k];
    for (const kid of kids) node.append(kid);
    return node;
  };

  const alertViaFrame = (kind, msg) => {
    const frame = document.createElement("iframe");
    document.body.appendChild(frame);
    const fn = frame.contentWindow[kind].bind(window);
    frame.remove();
    return fn(msg);
  };

  /* ---------------------------------------------------------------------
     3. settings store  (migrates the legacy settings blob once)
     --------------------------------------------------------------------- */
  const store = {
    data: {},
    setItem(path, value) {
      const parts = path.split(".");
      let cur = this.data;
      parts.forEach((p, i) => {
        if (i === parts.length - 1) cur[p] = value;
        else cur = cur[p] = cur[p] && typeof cur[p] === "object" ? cur[p] : {};
      });
      localStorage.setItem(STORE_KEY, JSON.stringify(this.data));
      return this.data;
    },
    deleteItem(path) {
      const parts = path.split(".");
      let cur = this.data;
      parts.forEach((p, i) => {
        if (i === parts.length - 1) delete cur[p];
        else cur = cur[p] && typeof cur[p] === "object" ? cur[p] : (cur[p] = {});
      });
      localStorage.setItem(STORE_KEY, JSON.stringify(this.data));
      return this.data;
    },
    setData(d) {
      this.data = d;
      localStorage.setItem(STORE_KEY, JSON.stringify(this.data));
    },
  };

  try {
    store.data = JSON.parse(localStorage.getItem(STORE_KEY) || "null") || null;
    if (!store.data) {
      /* read-only migration of the pre-rebrand key */
      const legacy = JSON.parse(localStorage.getItem("ZobroGUISettings") || "{}");
      store.data = legacy;
      ["backgroundColor", "cheatList", "contentBackground", "defaultButton",
       "disabledButton", "enabledButton", "infoColor", "inputColor", "textColor"]
        .forEach((k) => {
          if (store.data[k]) { store.setItem("theme." + k, store.data[k]); store.deleteItem(k); }
        });
      localStorage.setItem(STORE_KEY, JSON.stringify(store.data));
    }
  } catch (_) {
    store.setData({});
  }
  if (!store.data || typeof store.data !== "object") store.setData({});

  const theme = () => store.data.theme || {};
  const themeVar = (name, fallback) => theme()[name] || fallback;

  /* ---------------------------------------------------------------------
     4. gui shell
     --------------------------------------------------------------------- */
  document.querySelectorAll("#" + GUI_ID).forEach((n) => n.remove());

  const cssVars = el("style", {
    id: "eesa-variables",
    innerHTML:
      ":root{" +
      "--backgroundColor:" + themeVar("backgroundColor", "rgb(11, 194, 207)") + ";" +
      "--infoColor:" + themeVar("infoColor", "#9a49aa") + ";" +
      "--cheatList:" + themeVar("cheatList", "#9a49aa") + ";" +
      "--defaultButton:" + themeVar("defaultButton", "#9a49aa") + ";" +
      "--disabledButton:" + themeVar("disabledButton", "#A02626") + ";" +
      "--enabledButton:" + themeVar("enabledButton", "#47A547") + ";" +
      "--textColor:" + themeVar("textColor", "white") + ";" +
      "--inputColor:" + themeVar("inputColor", "#7a039d") + ";" +
      "--contentBackground:" + themeVar("contentBackground", "rgb(64, 17, 95)") + ";" +
      "}",
  });

  const cssRules = el("style", {
    innerHTML: `
.alertList::-webkit-scrollbar{display:none}
.alertList{-ms-overflow-style:none;scrollbar-width:none}
.contentWrapper::-webkit-scrollbar{display:none}
.contentWrapper{-ms-overflow-style:none;scrollbar-width:none}
.cheatButton{position:relative;display:flex;flex-direction:row;align-items:center;min-height:40px;width:190px;margin:4px 0;padding-left:30px;box-sizing:border-box;cursor:pointer;user-select:none;border-top-right-radius:5px;border-bottom-right-radius:5px;background-color:transparent;color:var(--textColor);transition:.2s linear;font-size:20px;font-weight:400;font-family:Nunito,sans-serif}
.cheatButton:hover{background-color:var(--textColor);color:var(--defaultButton)}
.cheatInput,select{min-width:200px;padding-block:5px;font-family:Nunito,sans-serif;font-weight:400;font-size:16px;background-color:var(--inputColor);box-shadow:inset 0 6px rgb(0 0 0 / 20%);margin:3px;color:var(--textColor)}
.bigButton:hover{filter:brightness(110%);transform:translateY(-2px)}
.bigButton:active{transform:translateY(2px)}
.cheatList::-webkit-scrollbar{width:10px}
.cheatList::-webkit-scrollbar-track{background:var(--cheatList)}
.cheatList::-webkit-scrollbar-thumb{background:var(--cheatList);box-shadow:inset -10px 0 rgb(0 0 0 / 20%)}
.cheatList::-webkit-scrollbar-thumb:hover{box-shadow:inset -10px 0 rgb(0 0 0 / 30%)}
.scriptButton:hover{filter:brightness(120%)}
.cheatInput{max-width:200px;border:none;border-radius:7px;caret-color:var(--textColor)}
.cheatInput::placeholder{color:var(--textColor)}
.cheatInput:focus,select:focus{outline:0}
.cheatInput::-webkit-inner-spin-button,.cheatInput::-webkit-outer-spin-button{-webkit-appearance:none;margin:0}
.cheatInput[type=number]{-moz-appearance:textfield}
select{border:none;border-radius:7px;text-align:center}
.scriptButton{align-items:center;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;margin:10px;padding:5px 5px 11px;position:relative;width:250px;font-family:Nunito,sans-serif;font-weight:400;color:var(--textColor);box-shadow:inset 0 -6px rgb(0 0 0 / 20%);border-radius:7px;cursor:pointer;transition:filter .25s}
.tooltip::after{content:"";position:absolute;width:10px;height:10px;background-color:inherit;top:-5px;left:50%;margin-left:-6px;transform:rotate(135deg)}
#${GUI_ID} .chat-body.open{display:block}
#${GUI_ID} #eesa-controls,#${GUI_ID} #eesa-control-buttons{touch-action:none}
#${GUI_ID} .scriptButton:active{transform:translateY(1px)}

/* phones and narrow windows: rail becomes a top strip, content goes full width */
@media (max-width: 820px){
#${GUI_ID}{top:0 !important;left:0 !important;width:100% !important;max-width:none !important;max-height:none !important;height:100vh !important;height:100dvh !important;transform:none !important;border-radius:0 !important}
#${GUI_ID} #eesa-controls{left:0 !important;top:0 !important;width:100% !important;height:44px !important;font-size:10px !important;padding:0 8px !important;border-radius:0 !important;display:block !important;line-height:44px !important;text-align:center;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#${GUI_ID} .cheatList{top:44px !important;left:0 !important;width:100% !important;height:60px !important;flex-direction:row !important;overflow-x:auto !important;overflow-y:hidden !important;padding:4px 6px !important;gap:4px !important;font-size:12px !important;box-shadow:inset 0 -6px rgb(0 0 0 / 20%) !important;-webkit-overflow-scrolling:touch;overscroll-behavior:contain}
#${GUI_ID} .cheatList>span{display:none !important}
#${GUI_ID} .cheatButton{width:auto !important;min-width:74px !important;flex:0 0 auto !important;flex-direction:column !important;justify-content:center !important;min-height:50px !important;margin:0 !important;padding:3px 6px !important;font-size:10px !important;line-height:1.15 !important;border-radius:7px !important;text-align:center}
#${GUI_ID} .cheatButton img{height:20px !important;margin:0 0 2px 0 !important}
#${GUI_ID} .contentWrapper{left:0 !important;top:104px !important;width:100% !important;height:calc(100vh - 104px) !important;height:calc(100dvh - 104px) !important;border-radius:0 !important}
#${GUI_ID} #eesa-content{inset:36px 8px 10px 8px !important}
#${GUI_ID} .scriptButton{width:calc(50% - 10px) !important;margin:5px !important;padding:8px 5px !important}
#${GUI_ID} .cheatName{font-size:15px !important;text-align:center}
#${GUI_ID} .cheatInput,#${GUI_ID} select{min-width:0 !important;width:100% !important;max-width:none !important;font-size:13px !important;margin:3px 0 !important}
#${GUI_ID} .headerText{top:-26px !important;height:38px !important}
#${GUI_ID} .headerText div{font-size:19px !important}
#${GUI_ID} #eesa-control-buttons{width:120px !important;height:44px !important}
#${GUI_ID} #eesa-control-buttons button{width:40px !important;height:44px !important;font-size:1.3rem !important}
#${GUI_ID} .alertContainer{margin:8px !important;width:auto !important;height:calc(100vh - 180px) !important;height:calc(100dvh - 180px) !important}
#${GUI_ID} .alertList{height:calc(100vh - 215px) !important;height:calc(100dvh - 215px) !important}
}
`,
  });

  const background = el("div", {
    id: "eesa-background",
    style: {
      display: "block", top: "0", left: "0", height: "100%", overflowY: "hidden",
      overflowX: "hidden", position: "absolute", width: "100%",
      background: "var(--backgroundColor)", visibility: "visible",
    },
  },
    el("div", {
      style: {
        backgroundImage: "url(https://ac.blooket.com/dashboard/65a43218fd1cabe52bdf1cda34613e9e.png)",
        display: "block", height: "200%", position: "absolute", width: "200%",
        top: "50%", left: "50%", backgroundPositionX: "-100px", backgroundPositionY: "-100px",
        backgroundSize: "550px", visibility: "visible",
        transform: "translate(-50%,-50%) rotate(15deg)", opacity: "0.175",
      },
    })
  );

  const controls = el("div", {
    id: "eesa-controls",
    style: {
      display: "flex", alignItems: "center", justifyContent: "center",
      paddingBottom: "8px", paddingInline: "15px", position: "absolute",
      left: "220px", top: "0", zIndex: "5", height: "52px", width: "max-content",
      background: "var(--infoColor)",
      boxShadow: "inset 0 -8px rgb(0 0 0 / 20%), 0 0 4px rgb(0 0 0 / 15%)",
      borderBottomRightRadius: "10px", color: "var(--textColor)",
      fontFamily: "Nunito, sans-serif", fontWeight: "700", userSelect: "none",
      cursor: "move", touchAction: "none",
    },
    update(hide, close) {
      const label = (k) =>
        [k.ctrl && "Ctrl", k.shift && "Shift", k.alt && "Alt", k.key && k.key.toUpperCase()]
          .filter(Boolean).join(" + ");
      controls.innerText = label(hide) + " to hide | " + label(close) + " for quick disable. Click and drag here";
    },
  });
  controls.update(store.data.hide || HIDE_DEF, store.data.close || CLOSE_DEF);

  const closeBtn = el("button", {
    style: {
      height: "55px", width: "55px", fontFamily: "Nunito", color: "white",
      backgroundColor: "red", border: "none", fontSize: "2rem", fontWeight: "bolder",
      cursor: "pointer",
    },
    innerHTML: "X",
  });

  const minBtn = el("button", {
    style: {
      height: "55px", width: "55px", fontFamily: "Nunito", color: "white",
      backgroundColor: "grey", border: "none", fontSize: "2rem", fontWeight: "bolder",
      cursor: "pointer",
    },
    innerHTML: "-",
  });

  const dragBtn = el("button", {
    style: {
      height: "55px", width: "55px", fontFamily: "Nunito", color: "white",
      backgroundColor: "#00a0ff", border: "none", fontSize: "2rem", cursor: "move",
      touchAction: "none",
    },
    innerHTML: "&#10021;",
  });

  const controlButtons = el("div", {
    id: "eesa-control-buttons",
    style: {
      display: "flex", alignItems: "center", justifyContent: "center",
      position: "absolute", right: "0", bottom: "0", zIndex: "5",
      height: "55px", width: "165px", background: "transparent",
      borderLeft: "3px solid black", borderTop: "3px solid black",
      borderTopLeftRadius: "10px", color: "white",
      fontFamily: "Nunito, sans-serif", fontWeight: "700", userSelect: "text",
      overflow: "hidden", pointerEvents: "all",
    },
  }, dragBtn, minBtn, closeBtn);

  const tooltip = el("div", {
    className: "tooltip",
    style: {
      position: "absolute", top: "0", left: "0", backgroundColor: "black",
      height: "fit-content", maxWidth: "300px", zIndex: "5", borderRadius: "7.5px",
      color: "white", display: "flex", justifyContent: "center", alignItems: "center",
      padding: "5px", paddingInline: "15px", pointerEvents: "none",
      opacity: "0", textAlign: "center",
    },
    innerText: "description",
  });

  const headerBox = el("div", {
    className: "headerText",
    style: {
      boxSizing: "border-box", display: "block", height: "45px", left: "-10px",
      padding: "4px 4px 8px", position: "absolute", top: "-28px",
      backgroundColor: "#ef7426",
      boxShadow: "0 4px rgb(0 0 0 / 20%), inset 0 -4px rgb(0 0 0 / 20%)",
      borderRadius: "7px",
    },
  },
    el("div", {
      style: {
        alignItems: "center", boxSizing: "border-box", display: "flex", height: "100%",
        justifyContent: "center", padding: "0 15px", width: "100%",
        fontFamily: "Titan One, sans-serif", fontSize: "26px", fontWeight: "400",
        textShadow: "-1px -1px 0 #646464, 1px -1px 0 #646464, -1px 1px 0 #646464, 2px 2px 0 #646464",
        color: "white",
        background: "linear-gradient(#fcd843,#fcd843 50%,#feb31a 50.01%,#feb31a)",
        borderRadius: "5px",
      },
    })
  );

  const contentBox = el("div", {
    style: {
      alignItems: "center", boxSizing: "border-box", display: "flex", flexDirection: "row",
      flexWrap: "wrap", justifyContent: "space-evenly", padding: "20px 5px 20px",
      position: "relative", width: "100%", fontFamily: "Nunito, sans-serif",
      fontWeight: "400", color: "var(--textColor)", background: "var(--contentBackground)",
      boxShadow: "inset 0 -6px rgb(0 0 0 / 20%)", borderRadius: "7px",
    },
  }, headerBox, tooltip);

  const contentWrapper = el("div", {
    className: "contentWrapper",
    style: {
      position: "absolute", left: "220px", top: "70px", overflowY: "scroll",
      width: "calc(100% - 220px)", height: "calc(100% - 70px)", borderRadius: "7px",
    },
  },
    el("div", {
      id: "eesa-content",
      style: { position: "absolute", inset: "27px 50px 50px 50px" },
    }, contentBox)
  );

  const cheatList = el("div", {
    className: "cheatList",
    style: {
      overflowY: "scroll", background: "var(--cheatList)",
      boxShadow: "inset -10px 0 rgb(0 0 0 / 20%)", zIndex: "5", width: "220px",
      position: "absolute", top: "0", left: "0", height: "100%",
      fontFamily: "Titan One", color: "var(--textColor)", fontSize: "40px",
      textAlign: "center", padding: "20px 10px 20px 0", boxSizing: "border-box",
      display: "flex", flexDirection: "column", userSelect: "none",
    },
    innerHTML: '<span style="text-shadow:1px 1px rgb(0 0 0 / 40%);font-size:.8em">' +
      BRAND + "&#39;s Cheats<sup>v2.2</sup></span>",
  });

  const shell = el("div", {
    style: {
      width: "100%", height: "100%", position: "relative",
      outline: "3px solid #3a3a3a", borderRadius: "15px", overflow: "hidden",
    },
  }, background, controls, controlButtons, cheatList, contentWrapper);

  const scaleNow = Math.min(Math.max(Number(store.data.scale) || 1, 0.25), 1);
  const boxW = Math.min(window.innerWidth - 20, 1000);
  const boxH = Math.min(window.innerHeight - 20, 600);

  /* keep at least a grab handle's worth of the panel inside the viewport */
  const clampX = (v) =>
    Math.min(Math.max(v, 60 - boxW * scaleNow), Math.max(0, window.innerWidth - 60));
  const clampY = (v) =>
    Math.min(Math.max(v, 0), Math.max(0, window.innerHeight - 60));

  const savedPos = store.data.pos || {};
  const startLeft = clampX(
    Number.isFinite(savedPos.left)
      ? savedPos.left
      : Math.max(10, (window.innerWidth - boxW * scaleNow) / 2)
  );
  const startTop = clampY(
    Number.isFinite(savedPos.top)
      ? savedPos.top
      : Math.max(10, (window.innerHeight - boxH * scaleNow) / 2)
  );

  const gui = el("div", {
    id: GUI_ID,
    style: {
      top: startTop + "px",
      left: startLeft + "px",
      /* origin at 0 0 means left/top and getBoundingClientRect agree,
         which is what makes the drag maths survive a scale factor */
      transformOrigin: "0 0",
      transform: "scale(" + scaleNow + ")",
      position: "fixed", height: "80%", width: "80%",
      maxHeight: "600px", maxWidth: "1000px", zIndex: "999", display: "block",
    },
  }, cssVars, cssRules, shell);

  document.body.appendChild(gui);

  /* window resize or a rotate can leave the panel half off screen */
  const relayout = () => {
    const rect = gui.getBoundingClientRect();
    const s = gui.offsetWidth ? rect.width / gui.offsetWidth : 1;
    const w = gui.offsetWidth * s;
    let left = parseFloat(gui.style.left) || 0;
    let top = parseFloat(gui.style.top) || 0;
    left = Math.min(Math.max(left, 60 - w), Math.max(0, window.innerWidth - 60));
    top = Math.min(Math.max(top, 0), Math.max(0, window.innerHeight - 60));
    gui.style.left = left + "px";
    gui.style.top = top + "px";
  };
  window.addEventListener("resize", relayout);
  relayout();

  /* ---------------------------------------------------------------------
     5. drag + keybind helpers
     --------------------------------------------------------------------- */
  /* ---------------------------------------------------------------------
     5. drag
        the old version attached pointermove/pointerup to `document` and
        hoped for the best. two failure modes made the panel stick to the
        cursor: (a) releasing outside the window never delivered pointerup,
        so the move handler stayed live forever; (b) a second pointerdown
        replaced the handlers and orphaned the first pair.
        now: pointer capture on the handle, one drag owner, and four ways
        to end (up, cancel, lost capture, window blur).
     --------------------------------------------------------------------- */
  const dragScale = (target) => {
    const w = target.offsetWidth;
    return w > 0 ? target.getBoundingClientRect().width / w : 1;
  };

  const makeDraggable = (handle, target) => {
    let drag = null;

    const stop = () => {
      if (!drag) return;
      const active = drag;
      drag = null;
      document.removeEventListener("pointermove", active.onMove);
      document.removeEventListener("pointerup", stop);
      document.removeEventListener("pointercancel", stop);
      document.removeEventListener("lostpointercapture", stop);
      handle.removeEventListener("lostpointercapture", stop);
      window.removeEventListener("blur", stop);
      document.documentElement.style.userSelect = "";
      document.documentElement.style.cursor = "";
      try { handle.releasePointerCapture(active.id); } catch (_) {}
      try {
        store.setItem("pos", {
          left: Math.round(parseFloat(target.style.left) || 0),
          top: Math.round(parseFloat(target.style.top) || 0),
        });
      } catch (_) {}
    };

    handle.addEventListener("pointerdown", (ev) => {
      if (drag) return;
      if (ev.button !== undefined && ev.button !== 0) return;
      ev.preventDefault();

      const rect = target.getBoundingClientRect();
      const scale = dragScale(target) || 1;
      drag = {
        id: ev.pointerId,
        x: ev.clientX,
        y: ev.clientY,
        left: rect.left,
        top: rect.top,
        scale,
        onMove: null,
      };

      drag.onMove = (e) => {
        if (!drag || e.pointerId !== drag.id) return;
        const w = target.offsetWidth * drag.scale;
        const h = target.offsetHeight * drag.scale;
        let left = drag.left + (e.clientX - drag.x) / drag.scale;
        let top = drag.top + (e.clientY - drag.y) / drag.scale;
        left = Math.min(Math.max(left, 60 - w), Math.max(0, window.innerWidth - 60));
        top = Math.min(Math.max(top, 0), Math.max(0, window.innerHeight - 60));
        target.style.left = left + "px";
        target.style.top = top + "px";
      };

      document.documentElement.style.userSelect = "none";
      document.documentElement.style.cursor = "grabbing";
      document.addEventListener("pointermove", drag.onMove);
      document.addEventListener("pointerup", stop);
      document.addEventListener("pointercancel", stop);
      document.addEventListener("lostpointercapture", stop);
      handle.addEventListener("lostpointercapture", stop);
      window.addEventListener("blur", stop);
      try { handle.setPointerCapture(ev.pointerId); } catch (_) {}
    });
  };

  const captureKeys = (onChange, scope = window) =>
    new Promise((resolve) => {
      const held = {};
      let shift = false, ctrl = false, alt = false, key;
      const down = (e) => {
        e.preventDefault();
        held[e.code] = true;
        shift = shift || e.shiftKey;
        ctrl = ctrl || e.ctrlKey;
        alt = alt || e.altKey;
        if (!["shift", "control", "alt", "meta"].includes(String(e.key).toLowerCase())) {
          key = String(e.key).toLowerCase();
        }
        if (onChange) onChange({ shift, ctrl, alt, key });
      };
      const up = (e) => {
        delete held[e.code];
        if (Object.keys(held).length) return;
        scope.removeEventListener("keydown", down);
        scope.removeEventListener("keyup", up);
        resolve({ shift, ctrl, alt, key });
      };
      scope.addEventListener("keydown", down);
      scope.addEventListener("keyup", up);
    });

  /* ---------------------------------------------------------------------
     6. panel renderer
     --------------------------------------------------------------------- */
  const runCheat = (cheat, node, inputs) => {
    const args = inputs.map((i) => {
      if (i.type === "number") return parseInt("0" + i.value) || 0;
      if (i.tagName === "SELECT") return JSON.parse(i.value);
      return i.data !== undefined ? i.data : i.value;
    });
    try {
      cheat.run.apply(cheat, args);
    } catch (err) {
      console.error("[" + BRAND + "] " + cheat.name + " failed:", err);
      log("error", "<strong>" + cheat.name + "</strong> threw: " + err.message);
    }
    if (cheat.type === "toggle") {
      node.style.background = cheat.enabled ? "var(--enabledButton)" : "var(--disabledButton)";
    }
    log(
      cheat.type === "toggle"
        ? (cheat.enabled ? "Enabled" : "Disabled") + " <strong>" + cheat.name + "</strong>"
        : "Ran <strong>" + cheat.name + "</strong>",
      cheat.type === "toggle" ? (cheat.enabled ? "var(--enabledButton)" : "var(--disabledButton)") : null
    );
  };

  /* a category switch can land mid-await while the previous panel is still
     building. the token makes the newest render the only one that writes. */
  let renderSeq = 0;

  const renderPanel = async (label, cheats, custom) => {
    const seq = ++renderSeq;
    contentBox.innerHTML = "";
    headerBox.firstChild.innerText = label + (custom ? "" : " Cheats");
    /* tooltip lives in contentBox too — innerHTML="" detaches it, so reattach */
    contentBox.append(headerBox, tooltip);

    for (const cheat of cheats) {
      if (seq !== renderSeq) return;
      /* input-bearing cheats are rebuilt every visit so their option lists
         (player names, boxes, fish) are not frozen at first render */
      if (!cheat.element || cheat.inputs) {
        const node = el("div", {
          className: "scriptButton",
          style: {
            background: cheat.type === "toggle"
              ? (cheat.enabled ? "var(--enabledButton)" : "var(--disabledButton)")
              : "var(--defaultButton)",
          },
        }, el("div", { className: "cheatName", innerHTML: cheat.name }));
        node.dataset.description = cheat.description || "";

        if (cheat.inputs && cheat.inputs.length) {
          for (const spec of cheat.inputs) {
            let options = [];
            try {
              options = await (typeof spec.options === "function" ? spec.options() : spec.options);
            } catch (_) { options = []; }
            if (seq !== renderSeq) return;

            if (spec.type === "options" && options && options.length) {
              const select = document.createElement("select");
              options.forEach((opt) => {
                const o = document.createElement("option");
                o.value = JSON.stringify(opt && opt.value !== undefined ? opt.value : opt);
                o.innerHTML = (opt && opt.name) || opt;
                select.appendChild(o);
              });
              node.appendChild(select);
              /* preselect the current value when a spec asks for one */
              if (spec.selected !== undefined) {
                const want = typeof spec.selected === "function" ? spec.selected() : spec.selected;
                if (want !== undefined && want !== null) {
                  select.value = JSON.stringify(want);
                }
              }
              /* live specs fire on selection, no need to click the title */
              if (spec.live) {
                select.addEventListener("change", () => {
                  runCheat(cheat, node, Array.from(node.querySelectorAll("input,select")));
                });
              }
            } else if (spec.type === "function") {
              const input = document.createElement("input");
              input.classList.add("cheatInput");
              input.placeholder = spec.name;
              input.style.textAlign = "center";
              input.readOnly = true;
              let busy = false;
              input.onclick = async () => {
                if (busy) return;
                busy = true;
                input.value = "Waiting for input...";
                input.data = await spec.function((v) => { input.value = v + "..."; });
                busy = false;
                input.value = String(input.value).replace(/\.\.\.$/, "");
              };
              node.appendChild(input);
            } else {
              const input = document.createElement("input");
              input.classList.add("cheatInput");
              if (spec.type === "number") {
                input.type = "number";
                if (spec.min !== undefined) input.min = spec.min;
                if (spec.max !== undefined) input.max = spec.max;
                input.value = spec.value !== undefined ? spec.value : (spec.min !== undefined ? spec.min : 0);
              }
              input.placeholder = spec.name;
              input.style.textAlign = "center";
              input.onkeyup = (ev) => {
                if (ev.key === "Enter") {
                  runCheat(cheat, node, Array.from(node.querySelectorAll("input,select")));
                }
              };
              node.appendChild(input);
            }
          }
        }

        node.onclick = (ev) => {
          const t = ev.target;
          const hit =
            t === node ||
            t.classList.contains("cheatName") ||
            (ev.key === "Enter" && t.classList.contains("cheatInput"));
          if (!hit) return;
          if (cheat.type === "toggle") cheat.enabled = !cheat.enabled;
          runCheat(cheat, node, Array.from(node.querySelectorAll("input,select")));
        };

        cheat.element = node;
      }
      contentBox.appendChild(cheat.element);
    }
  };

  const tooltipMove = (ev) => {
    const t = ev.target;
    if (t.className !== "cheatName" && t.className !== "scriptButton") {
      if (tooltip.style.opacity !== "0") {
        tooltip.animate([{ opacity: 0.9 }, { opacity: 0 }], { duration: 200 });
        tooltip.style.opacity = "0";
      }
      return;
    }
    const btn = t.className === "scriptButton" ? t : t.parentElement;
    if (tooltip.innerText === btn.dataset.description && tooltip.style.opacity === "0.9") return;
    const r = btn.getBoundingClientRect();
    const p = btn.offsetParent.getBoundingClientRect();
    tooltip.innerText = btn.dataset.description || "";
    if (tooltip.style.opacity === "0") {
      tooltip.animate([{ opacity: 0 }, { opacity: 0.9 }], { duration: 200 });
      tooltip.style.opacity = "0.9";
    }
    tooltip.style.left = r.x - p.x + (r.width - tooltip.clientWidth) / 2 + "px";
    tooltip.style.top = r.y - p.y + r.height + "px";
  };
  gui.addEventListener("mousemove", tooltipMove);

  /* ---------------------------------------------------------------------
     7. log + leaderboard module
     --------------------------------------------------------------------- */
  const logList = el("ul", {
    className: "alertList",
    style: {
      margin: "10px 10px 0 10px", padding: "0", listStyleType: "none",
      display: "flex", flexDirection: "column-reverse", height: "355px",
      overflowY: "scroll", wordWrap: "break-word",
    },
  }, el("li", { style: { margin: "5px" } },
    el("span", { style: { color: "var(--textColor)" }, innerText: "[LOG] GUI opened" })));

  const logPanel = el("div", {
    className: "alertContainer",
    style: {
      margin: "15px 15px 5px 15px", backgroundColor: "rgb(0 0 0 / 50%)",
      width: "95%", height: "370px", borderRadius: "7px", display: "block",
    },
  }, logList);

  const log = (msg, color) =>
    logList.prepend(el("li", { style: { margin: "5px" } },
      el("span", { style: { color: color || "var(--textColor)" }, innerHTML: "[LOG] " + msg })));
  window.__eesaLog = (msg) => log(msg);

  const numberFmt = (n = 0) => {
    if (n < 1000) return String(n);
    const units = ["", "K", "M", "B", "T"];
    const idx = Math.floor((String(n).length - 1) / 3);
    if (idx < units.length) {
      let out = 0;
      for (let p = 3; p >= 1; p--) {
        out = parseFloat((n / Math.pow(1000, idx)).toPrecision(p));
        if (String(out).replace(/[^a-zA-Z 0-9]+/g, "").length <= 3) break;
      }
      if (out % 1 !== 0) out = out.toFixed(1);
      return out + units[idx];
    }
    let m = n, e = 0;
    while (m >= 100) { m = Math.floor(m / 10); e++; }
    const sup = ["\u2070", "\u00b9", "\u00b2", "\u00b3", "\u2074", "\u2075", "\u2076", "\u2077", "\u2078", "\u2079"];
    let exp = "";
    for (const d of String(e + 1)) exp += sup[Number(d)];
    return m / 10 + " \u00d7 10" + exp;
  };

  const boardList = el("ol", {
    className: "alertList",
    style: {
      marginTop: "10px", padding: "0", listStyleType: "decimal", width: "100%",
      height: "355px", overflowY: "scroll", wordWrap: "break-word",
    },
  });

  const boardPanel = el("div", {
    className: "alertContainer",
    style: {
      margin: "15px 15px 5px 15px", backgroundColor: "rgb(0 0 0 / 50%)",
      width: "95%", height: "370px", borderRadius: "7px", display: "flex",
      alignItems: "center", justifyContent: "center",
    },
  }, boardList);

  const board = {
    panel: boardPanel,
    list: boardList,
    update(rows) {
      const me = stateNode()?.props?.client?.name;
      boardList.innerHTML = "";
      for (const row of rows) {
        boardList.append(el("li", {
          style: {
            fontSize: "2rem", paddingInline: "15px", paddingBlock: "1.25px",
            position: "relative", borderBottom: "2px solid orange",
            color: row.name === me ? "#00FF00" : "#FFFFFF",
          },
        }, row.name, el("span", { innerText: numberFmt(parseInt(row.value) || 0), style: { float: "right" } })));
      }
    },
  };

  const alerts = [{
    element: logPanel,
    addLog: (msg, color) => log(msg, color),
    addAlert: (name, text) =>
      logList.prepend(el("li", { style: { margin: "5px" } },
        el("strong", {}, name), " ", text)),
    data: {},
    connection: null,
  }];

  /* ---------------------------------------------------------------------
     8. blooket state accessor (single source, guarded)
     --------------------------------------------------------------------- */
  /* react hangs its fiber off an enumerable own prop with a hashed name,
     so the index of that prop is not stable across builds. scan them all. */
  const fiberOwner = (node) => {
    if (!node) return null;
    for (const value of Object.values(node)) {
      const kids = value && value.children;
      if (!kids || !kids.length) continue;
      const owner = kids[0] && kids[0]._owner;
      if (owner && owner.stateNode) return owner;
    }
    return null;
  };

  const findStateNode = (root = document.querySelector("body>div")) => {
    if (!root) return null;
    let cursor = root;
    while (cursor) {
      const owner = fiberOwner(cursor);
      if (owner) return owner.stateNode;
      cursor = cursor.querySelector(":scope>div");
    }
    return null;
  };
  const stateNode = () => findStateNode() || null;

  const findOwner = () => fiberOwner(document.querySelector("#app>div>div"));

  /* ---------------------------------------------------------------------
     9. shared data tables
     --------------------------------------------------------------------- */
  const BANNERS = Object.entries({
    Starter: "starter", Fire: "fire", "Tech Chip": "techChip", Shamrocks: "shamrocks",
    "Orange Ice Pop": "orangeIcePop", Slime: "slime", Sushi: "sushi",
    "Falling Blocks": "fallingBlocks", Racetrack: "racetrack", "Football Field": "footballField",
    "Ice Cream Sandwich": "iceCreamSandwich", "Winter Landscape": "winterLandscape",
    Leaves: "leaves", "Music Class": "musicClass", "Science Class": "scienceClass",
    "Art Class": "artClass", Clockwork: "clockwork", "Hockey Rink": "hockeyRink",
    "Outer Space": "outerSpace", "Soccer Field": "soccerField", Ice: "ice",
    "Toaster Pastry": "toasterPastry", "Fish Tank": "fishTank", Theater: "theater",
    Farm: "farm", Spooky: "spooky", "Spooky Cat": "spookyCat", "Spooky Window": "spookyWindow",
    Frankenstein: "frankenstein", Ghosts: "ghosts", Mummy: "mummy", Spiders: "spiders",
    Coffin: "coffin", Pumpkins: "pumpkins", "Christmas Tree": "christmasTree",
    Chalkboard: "chalkboard", Balloons: "balloons", Skateboard: "skateboard",
    Sunset: "sunset", Tiger: "tiger", "Pirate Map": "pirateMap", Pencil: "pencil",
    "Road Sign": "roadSign", "Corn Dog": "cornDog", Leaf: "leaf", "Chili Pepper": "chiliPepper",
    "Love Letter": "loveLetter", Gifts: "gifts", "Winter Train": "winterTrain",
    "Winter Drive": "winterDrive", Workbench: "workbench", Harvest: "harvest",
    Chocolate: "chocolate", "Fall Picnic": "fallPicnic", Bookshelf: "bookshelf",
    "Easter Pattern": "easterPattern", Carrot: "carrot", "Easter Field": "easterField",
    Garden: "garden", Bakery: "bakery", "Gummy Worm": "gummyWorm",
    "Basketball Court": "basketballCourt", "Flying Kite": "flyingKite", "Hot Dog": "hotDog",
    "Japanese Garden": "japaneseGarden", Sandwich: "sandwich", Ruler: "ruler",
    "Ball Pit": "ballPit", Xylophone: "xylophone", "Holiday Lights": "holidayLights",
    "Ice Cream Truck": "iceCreamTruck", "Holiday Gift Wrap": "holidayGiftWrap",
    "Winter Sweater": "winterSweater", "Holiday Ornaments": "holidayOrnaments",
    Watermelon: "watermelon", Baguette: "baguette", Rollerblades: "rollerblades",
    Surfboard: "surfboard", Cookout: "cookout", Comic: "comic", Crayon: "crayon",
    Lightning: "lightning", Baseball: "baseball", "Shamrock Coins": "shamrockCoins",
    "End Of The Rainbow": "endRainbow", Marker: "marker", Pizza: "pizza",
    "Alphabet Soup": "alphabetSoup",
  }).map(([name, value]) => ({ name, value }));

  const BLOOK_NAMES = (
    "Chick Chicken Cow Goat Horse Pig Sheep Duck Alpaca Dog Cat Rabbit Goldfish Hamster Turtle " +
    "Kitten Puppy Bear Moose Fox Raccoon Squirrel Owl Hedgehog Deer Wolf Beaver Tiger Orangutan " +
    "Cockatoo Parrot Anaconda Jaguar Macaw Toucan Panther Capuchin Gorilla Hippo Rhino Giraffe " +
    "Snowy Owl Polar Bear Arctic Fox Baby Penguin Penguin Arctic Hare Seal Walrus Witch Wizard Elf " +
    "Fairy Slime Monster Jester Dragon Queen Unicorn King Two of Spades Eat Me Drink Me Alice " +
    "Queen of Hearts Dormouse White Rabbit Cheshire Cat Caterpillar Mad Hatter King of Hearts " +
    "Toast Cereal Yogurt Breakfast Combo Orange Juice Milk Waffle Pancakes French Toast Pizza " +
    "Earth Meteor Stars Alien Planet UFO Spaceship Astronaut Lil Bot Lovely Bot Angry Bot Happy Bot " +
    "Watson Buddy Bot Brainy Bot Mega Bot Old Boot Jellyfish Clownfish Frog Crab Pufferfish Blobfish " +
    "Octopus Narwhal Dolphin Baby Shark Megalodon Panda Sloth Tenrec Flamingo Zebra Elephant Lemur " +
    "Peacock Chameleon Lion Amber Dino Egg Dino Fossil Stegosaurus Velociraptor Brontosaurus " +
    "Triceratops Tyrannosaurus Rex Ice Bat Ice Bug Ice Elemental Rock Monster Dink Donk Bush Monster " +
    "Yeti Dingo Echidna Koala Kookaburra Platypus Joey Kangaroo Crocodile Sugar Glider Deckhand " +
    "Buccaneer Swashbuckler Treasure Map Seagull Jolly Pirate Pirate Ship Kraken Captain Blackbeard " +
    "Snow Globe Holiday Gift Hot Chocolate Holiday Wreath Stocking Gingerbread Man Gingerbread House " +
    "Reindeer Snowman Santa Claus Pumpkin Swamp Monster Frankenstein Vampire Zombie Mummy Caramel Apple " +
    "Candy Corn Werewolf Ghost Rainbow Jellyfish Blizzard Clownfish Lovely Frog Lucky Frog Spring Frog " +
    "Poison Dart Frog Lucky Hamster Chocolate Rabbit Spring Rabbit Lemon Crab Pirate Pufferfish " +
    "Donut Blobfish Crimson Octopus Rainbow Narwhal Frost Wreath Tropical Globe New York Snow Globe " +
    "London Snow Globe Japan Snow Globe Egypt Snow Globe Paris Snow Globe Red Sweater Snowman " +
    "Blue Sweater Snowman Elf Sweater Snowman Santa Claws Cookies Combo Chilly Flamingo Snowy Bush Monster " +
    "Nutcracker Koala Ice Slime Frozen Fossil Ice Crab Rainbow Panda White Peacock Tiger Zebra " +
    "Teal Platypus Red Astronaut Orange Astronaut Yellow Astronaut Lime Astronaut Green Astronaut " +
    "Cyan Astronaut Blue Astronaut Pink Astronaut Purple Astronaut Brown Astronaut Black Astronaut " +
    "Lovely Planet Lovely Peacock Haunted Pumpkin Pumpkin Cookie Ghost Cookie Red Gummy Bear " +
    "Blue Gummy Bear Green Gummy Bear Chick Chicken Chicken Chick Raccoon Bandit Owl Sheriff " +
    "Vampire Frog Pumpkin King Leprechaun Anaconda Wizard Spooky Pumpkin Spooky Mummy Agent Owl " +
    "Master Elf Party Pig Wise Owl Spooky Ghost Phantom King Tim the Alien Rainbow Astronaut Hamsta Claus " +
    "Light Blue Black Red Purple Pink Orange Lime Green Teal Tan Maroon Gray Mint Salmon Burgandy " +
    "Baby Blue Dust Brown DullBlue Yellow Blue"
  ).split(" ").filter((v, i, a) => a.indexOf(v) === i);

  /* pack: [name, color, class, rarity, cash[], time[], price[]] */
  const FACTORY_BLOOKS = [
    ["Chick","#ffcd05","\u{1F33D}","Common",[3,7,65,400,2500],[1,1,1,1,1],[300,3000,30000,200000]],
    ["Chicken","#ed1c24","\u{1F33D}","Common",[10,40,200,1400,10000],[5,4,3,2,1],[570,4000,50000,800000]],
    ["Cow","#58595b","\u{1F33D}","Common",[25,75,1500,25000,250000],[15,10,10,10,5],[500,9500,160000,4000000]],
    ["Duck","#4ab96d","\u{1F33D}","Common",[4,24,200,3000,40000],[3,3,3,3,3],[450,4200,70000,1100000]],
    ["Goat","#c59a74","\u{1F33D}","Common",[5,28,200,1300,12000],[3,3,2,2,2],[500,6400,45000,500000]],
    ["Horse","#995b3c","\u{1F33D}","Common",[5,20,270,1800,15000],[2,2,2,2,2],[550,8200,65000,600000]],
    ["Pig","#f6a9cb","\u{1F33D}","Common",[20,50,1300,8000,80000],[7,7,7,7,5],[400,11000,80000,1300000]],
    ["Sheep","#414042","\u{1F33D}","Common",[6,25,250,1500,11000],[3,3,3,2,2],[500,5000,50000,430000]],
    ["Cat","#f49849","\u{1F43E}","Common",[5,18,170,1700,13000],[2,2,2,2,2],[480,5500,60000,500000]],
    ["Dog","#995b3c","\u{1F43E}","Common",[7,25,220,1900,9000],[3,3,2,2,1],[460,6600,70000,730000]],
    ["Goldfish","#f18221","\u{1F43E}","Common",[5,40,350,3500,35000],[3,3,3,3,3],[750,7200,84000,950000]],
    ["Rabbit","#e7bf9a","\u{1F43E}","Common",[3,18,185,800,7000],[2,2,2,1,1],[500,5800,56000,550000]],
    ["Hamster","#ce9176","\u{1F43E}","Common",[10,45,450,4500,45000],[4,4,4,4,4],[650,6500,80000,930000]],
    ["Turtle","#619a3c","\u{1F43E}","Common",[23,120,1400,15000,170000],[10,10,10,10,10],[700,8500,110000,1300000]],
    ["Puppy","#414042","\u{1F43E}","Common",[4,10,75,500,3000],[1,1,1,1,1],[450,4000,35000,250000]],
    ["Kitten","#58595b","\u{1F43E}","Common",[4,8,60,400,2000],[1,1,1,1,1],[350,3500,26000,170000]],
    ["Bear","#995b3c","\u{1F332}","Common",[12,70,550,4500,100000],[7,7,6,5,5],[550,5500,63000,1600000]],
    ["Moose","#995b3c","\u{1F332}","Common",[8,45,400,3500,26000],[5,5,4,4,3],[520,6500,58000,700000]],
    ["Fox","#f49849","\u{1F332}","Common",[7,15,80,550,3000],[2,2,1,1,1],[400,4000,36000,240000]],
    ["Raccoon","#6d6e71","\u{1F332}","Common",[5,14,185,1900,19000],[2,2,2,2,2],[400,5000,71000,800000]],
    ["Squirrel","#d25927","\u{1F332}","Common",[3,10,65,470,2600],[1,1,1,1,1],[420,3600,32000,210000]],
    ["Owl","#594a42","\u{1F332}","Common",[4,17,155,1500,15000],[2,2,2,2,2],[500,4800,55000,580000]],
    ["Hedgehog","#3f312b","\u{1F332}","Common",[11,37,340,2200,30000],[5,4,3,2,2],[540,7000,77000,1200000]],
    ["Seal","#7ca1d5","\u2744\uFE0F","Common",[6,17,150,1200,13000],[2,2,2,2,2],[480,4500,43000,520000]],
    ["Arctic Fox","#7ca1d5","\u2744\uFE0F","Common",[5,18,180,850,8500],[2,2,2,1,1],[520,550,61000,680000]],
    ["Snowy Owl","#feda3f","\u2744\uFE0F","Common",[5,20,190,1900,16000],[3,3,2,2,2],[370,5300,76000,620000]],
    ["Arctic Hare","#7ca1d5","\u2744\uFE0F","Common",[6,19,85,900,7000],[2,2,1,1,1],[540,5200,66000,550000]],
    ["Penguin","#fb8640","\u2744\uFE0F","Common",[4,21,310,3200,33000],[3,3,3,3,3],[400,6500,76000,870000]],
    ["Baby Penguin","#414042","\u2744\uFE0F","Common",[3,8,70,450,2700],[1,1,1,1,1],[420,3300,33000,230000]],
    ["Polar Bear","#7ca1d5","\u2744\uFE0F","Common",[12,75,700,6500,85000],[8,7,6,5,5],[630,7000,91000,1400000]],
    ["Walrus","#7d4f33","\u2744\uFE0F","Common",[11,46,420,3700,51000],[5,5,4,4,4],[550,6200,68000,1000000]],
    ["Tiger","#f18221","\u{1F334}","Common",[6,20,100,975,7500],[3,3,1,1,1],[390,6000,70000,610000]],
    ["Jaguar","#fbb040","\u{1F334}","Common",[8,28,230,1600,17000],[3,3,2,2,2],[390,6000,70000,610000]],
    ["Toucan","#ffca34","\u{1F334}","Common",[9,20,175,625,3800],[2,2,2,1,1],[520,4800,42000,300000]],
    ["Cockatoo","#7ca1d5","\u{1F334}","Common",[6,35,160,1700,18000],[4,4,2,2,2],[500,5000,63000,700000]],
    ["Macaw","#00aeef","\u{1F334}","Common",[3,8,85,850,8500],[1,1,1,1,1],[480,5400,62000,630000]],
    ["Parrot","#ed1c24","\u{1F334}","Common",[3,9,90,900,9000],[1,1,1,1,1],[540,5700,65000,690000]],
    ["Panther","#2f2c38","\u{1F334}","Common",[12,28,215,2100,21000],[5,3,2,2,2],[530,6500,76000,870000]],
    ["Anaconda","#8a9143","\u{1F334}","Common",[3,15,85,1500,7600],[1,2,1,2,1],[410,5100,58000,590000]],
    ["Orangutan","#bc6234","\u{1F334}","Common",[13,52,570,4300,70000],[5,5,5,4,4],[600,7000,80000,1400000]],
    ["Capuchin","#e0b0a6","\u{1F334}","Common",[4,14,160,780,8200],[2,2,2,1,1],[390,4700,57000,680000]],
    ["Elf","#a7d054","\u2694\uFE0F","Uncommon",[5000,15000,150000,1500000,10000000],[1,1,1,1,1],[800000,9000000,110000000,800000000]],
    ["Witch","#4ab96d","\u2694\uFE0F","Uncommon",[18000,60000,40000,4000000,35000000],[3,3,2,2,2],[1100000,12000000,150000000,1400000000]],
    ["Wizard","#5a459c","\u2694\uFE0F","Uncommon",[19500,65000,440000,4600000,4000000],[3,3,2,2,2],[1300000,13500000,160000000,1600000000]],
    ["Fairy","#df6d9c","\u2694\uFE0F","Uncommon",[18500,60000,620000,4400000,38000000],[3,3,3,2,2],[1200000,12500000,15000000,1500000000]],
    ["Slime Monster","#2fa04a","\u2694\uFE0F","Uncommon",[35000,140000,1000000,11000000,110000000],[5,5,4,4,4],[1600000,15000000,200000000,2300000000]],
    ["Jester","#be1e2d","\u2694\uFE0F","Rare",[25000,100000,680000,6500000,32000000],[3,3,2,2,1],[2000000,21000000,230000000,2600000000]],
    ["Dragon","#2fa04a","\u2694\uFE0F","Rare",[36000,150000,1500000,15000000,150000000],[4,4,4,4,4],[2300000,24000000,270000000,3000000000]],
    ["Unicorn","#f6afce","\u2694\uFE0F","Epic",[24000,150000,1400000,7000000,75000000],[2,2,2,1,1],[4500000,45000000,550000000,6500000000]],
    ["Queen","#9e1f63","\u2694\uFE0F","Rare",[24000,95000,950000,9700000,95000000],[3,3,3,3,3],[1900000,20000000,230000000,2500000000]],
    ["King","#ee2640","\u2694\uFE0F","Legendary",[75000,400000,6000000,90000000,1250000000],[5,5,5,5,5],[6000000,95000000,1600000000,25000000000]],
    ["Two of Spades","#414042","\u{1F3F0}","Uncommon",[4500,14000,140000,1400000,9000000],[1,1,1,1,1],[770000,8300000,98000000,710000000]],
    ["Eat Me","#d58c55","\u{1F3F0}","Uncommon",[13000,45000,450000,4500000,50000000],[2,2,2,2,2],[1300000,14000000,160000000,2000000000]],
    ["Drink Me","#dd7399","\u{1F3F0}","Uncommon",[12000,40000,400000,4000000,45000000],[2,2,2,2,2],[1200000,12000000,140000000,1800000000]],
    ["Alice","#4cc9f5","\u{1F3F0}","Uncommon",[13000,42000,210000,2100000,23000000],[2,2,1,1,1],[1200000,13000000,150000000,1900000000]],
    ["Queen of Hearts","#d62027","\u{1F3F0}","Uncommon",[23000,87000,620000,7500000,90000000],[4,4,3,3,3],[1300000,13000000,180000000,2400000000]],
    ["Dormouse","#89d6f8","\u{1F3F0}","Rare",[17000,68000,700000,3500000,35000000],[2,2,1,1,1],[2000000,22000000,250000000,2800000000]],
    ["White Rabbit","#ffcd05","\u{1F3F0}","Rare",[26000,105000,1100000,7700000,72000000],[3,3,3,2,2],[2000000,23000000,280000000,2900000000]],
    ["Cheshire Cat","#dd7399","\u{1F3F0}","Rare",[32000,100000,900000,9000000,60000000],[4,3,3,3,2],[1800000,19000000,220000000,2400000000]],
    ["Caterpillar","#00c0f3","\u{1F3F0}","Epic",[10000,70000,650000,7500000,85000000],[1,1,1,1,1],[4200000,42000000,540000000,6900000000]],
    ["Mad Hatter","#914f93","\u{1F3F0}","Epic",[38000,250000,1500000,14000000,80000000],[3,3,2,2,1],[4800000,48000000,520000000,6600000000]],
    ["King of Hearts","#c62127","\u{1F3F0}","Legendary",[80000,420000,6800000,100000000,1500000000],[5,5,5,5,5],[7000000,110000000,1800000000,30000000000]],
    ["Earth","#416eb5","\u{1F680}","Uncommon",[15000,45000,600000,6500000,65000000],[3,3,3,3,3],[1000000,11000000,150000000,1700000000]],
    ["Meteor","#c68c3c","\u{1F680}","Uncommon",[23000,65000,700000,4500000,20000000],[5,4,3,2,1],[950000,13000000,160000000,1600000000]],
    ["Stars","#19184d","\u{1F680}","Uncommon",[10000,40000,200000,2000000,18000000],[2,2,1,1,1],[1400000,14000000,150000000,1500000000]],
    ["Alien","#8dc63f","\u{1F680}","Uncommon",[30000,100000,1000000,11000000,85000000],[4,4,4,4,4],[1500000,17000000,190000000,1700000000]],
    ["Planet","#9dc6ea","\u{1F680}","Rare",[25000,100000,900000,9000000,90000000],[3,3,3,3,3],[2000000,21000000,210000000,2400000000]],
    ["UFO","#a15095","\u{1F680}","Rare",[17000,70000,700000,7000000,70000000],[2,2,2,2,2],[2100000,23000000,250000000,2800000000]],
    ["Spaceship","#ffcb29","\u{1F680}","Epic",[60000,320000,2100000,15000000,85000000],[5,4,3,2,1],[4800000,46000000,540000000,6800000000]],
    ["Astronaut","#9bd4ee","\u{1F680}","Legendary",[45000,260000,2500000,38000000,550000000],[3,3,2,2,2],[6500000,100000000,1700000000,27000000000]],
    ["Lil Bot","#3e564a","\u{1F916}","Uncommon",[4000,12000,180000,1900000,25000000],[1,1,1,1,1],[730000,12000000,130000000,1900000000]],
    ["Lovely Bot","#f179af","\u{1F916}","Uncommon",[16000,65000,650000,4800000,42000000],[3,3,3,2,2],[1300000,14000000,170000000,1600000000]],
    ["Angry Bot","#f1613a","\u{1F916}","Uncommon",[22000,85000,800000,6200000,65000000],[4,4,4,3,3],[1200000,13000000,150000000,1700000000]],
    ["Happy Bot","#51ba6b","\u{1F916}","Uncommon",[11000,45000,500000,2500000,30000000],[2,2,2,1,1],[1400000,15000000,180000000,2400000000]],
    ["Watson","#d69b5a","\u{1F916}","Rare",[24000,100000,1000000,10000000,100000000],[3,3,3,3,3],[2000000,22000000,240000000,2600000000]],
    ["Buddy Bot","#9dc6ea","\u{1F916}","Rare",[22000,95000,650000,6500000,65000000],[3,3,2,2,2],[1900000,21000000,230000000,2500000000]],
    ["Brainy Bot","#9ecf7a","\u{1F916}","Epic",[50000,250000,2100000,21000000,170000000],[4,3,3,3,2],[5000000,46000000,500000000,6700000000]],
    ["Mega Bot","#d71f27","\u{1F916}","Legendary",[80000,430000,4200000,62000000,1000000000],[5,5,3,3,3],[7000000,120000000,1900000000,35000000000]],
  ].map(([name, color, cls, rarity, cash, time, price]) => ({
    name, color, class: cls, rarity, cash, time, price,
  }));

  const BLOOK_EMOJI_CLASS = (() => {
    const map = {};
    for (const b of FACTORY_BLOOKS) map[b.name] = b.class;
    return map;
  })();

  /* ---------------------------------------------------------------------
     10. cheat registry
     --------------------------------------------------------------------- */
  const questionOf = (sn) => sn.state.question || sn.props.client.question;

  const answerContainerClick = (sn) => {
    const q = questionOf(sn);
    if (!q) return;
    if (q.qType === "typing") {
      const wrap = document.querySelector("[class*='typingAnswerWrapper']");
      const holder = wrap ? Object.values(wrap)[1] : null;
      if (holder && holder.children && holder.children._owner) {
        holder.children._owner.stateNode.sendAnswer(q.answers[0]);
      }
      return;
    }
    const nodes = document.querySelectorAll("[class*='answerContainer']");
    const idx = q.answers.findIndex((a) => q.correctAnswers.includes(a));
    if (idx >= 0 && nodes[idx]) nodes[idx].click();
  };

  const C = {
    global: [
      {
        name: "Auto Answer",
        description: "Toggles auto answer on",
        type: "toggle",
        enabled: false,
        data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            try {
              const sn = stateNode();
              if (!sn) return;
              if (sn.state.stage === "feedback" || sn.state.feedback) {
                const fb = document.querySelector('[class*="feedback"]');
                if (fb && fb.firstChild) fb.firstChild.click();
                return;
              }
              answerContainerClick(sn);
            } catch (_) {}
          }, 50);
        },
      },
      {
        name: "Highlight Answers",
        description: "Toggles highlight answers on",
        type: "toggle",
        enabled: false,
        data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            try {
              const sn = stateNode();
              if (!sn) return;
              const q = questionOf(sn);
              if (!q) return;
              document.querySelectorAll('[class*="answerContainer"]').forEach((node, i) => {
                node.style.backgroundColor = q.correctAnswers.includes(q.answers[i])
                  ? "rgb(0, 207, 119)"
                  : "rgb(189, 15, 38)";
              });
            } catch (_) {}
          }, 50);
        },
      },
      {
        name: "Subtle Highlight Answers",
        description: "Removes the shadow from correct answers",
        type: "toggle",
        enabled: false,
        data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            try {
              const sn = stateNode();
              if (!sn) return;
              const q = questionOf(sn);
              if (!q) return;
              document.querySelectorAll('[class*="answerContainer"]').forEach((node, i) => {
                if (q.correctAnswers.includes(q.answers[i])) node.style.boxShadow = "unset";
              });
            } catch (_) {}
          }, 50);
        },
      },
      {
        name: "Freeze Leaderboard",
        description: "Freezes the leaderboard on the host's screen",
        type: "toggle",
        enabled: false,
        data: null,
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          const path = "c/" + sn.props.client.name + "/tat";
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            sn.props.liveGameController.removeVal(path);
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            sn.props.liveGameController.setVal({ path: path + "/Freeze", val: "freeze" });
          }, 25);
        },
      },
      {
        name: "Percent Auto Answer",
        description: "Answers correctly or incorrectly toward a target grade. Re-toggle to update the goal.",
        inputs: [{ name: "Target Grade", type: "number", min: 0, max: 100, value: 100 }],
        type: "toggle",
        enabled: false,
        data: null,
        run: function (target) {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          const goal = (target === undefined ? 100 : target) / 100;
          this.data = setInterval(() => {
            try {
              const sn = stateNode();
              if (!sn) return;
              if (sn.state.stage === "feedback" || sn.state.feedback) {
                const fb = document.querySelector('[class*="feedback"], [id*="feedback"]');
                if (fb && fb.firstChild) fb.firstChild.click();
                return;
              }
              const q = questionOf(sn);
              if (!q) return;
              let right = 0, wrong = 0;
              for (const k in sn.corrects || {}) right += sn.corrects[k];
              for (const k in sn.incorrects || {}) wrong += sn.incorrects[k];
              const total = right + wrong;
              const takeCorrect =
                total === 0 ||
                Math.abs(right / (total + 1) - goal) >= Math.abs((right + 1) / (total + 1) - goal);

              if (q.qType === "typing") {
                const wrap = document.querySelector("[class*='typingAnswerWrapper']");
                const holder = wrap ? Object.values(wrap)[1] : null;
                if (holder && holder.children && holder.children._owner) {
                  holder.children._owner.stateNode.sendAnswer(
                    takeCorrect ? q.answers[0] : Math.random().toString(36).substring(2)
                  );
                }
                return;
              }
              const nodes = document.querySelectorAll("[class*='answerContainer']");
              for (let i = 0; i < nodes.length; i++) {
                const isCorrect = q.correctAnswers.includes(q.answers[i]);
                if ((takeCorrect && isCorrect) || (!takeCorrect && !isCorrect)) {
                  nodes[i].click();
                  return;
                }
              }
              if (nodes[0]) nodes[0].click();
            } catch (_) {}
          }, 100);
        },
      },
      {
        name: "Use any Banner",
        description: "Sets any banner on your player",
        inputs: [{ name: "Banner", type: "options", options: () => BANNERS }],
        run: function (banner) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/bg",
            val: banner,
          });
        },
      },
      {
        name: "Use Banner IDs",
        description: "Enter a raw banner id",
        inputs: [{ name: "Banner ID", type: "text" }],
        run: function (id) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/bg",
            val: id,
          });
        },
      },
      {
        name: "Spam Buy Blooks",
        description: "Opens a box a set number of times",
        inputs: [
          {
            name: "Box",
            type: "options",
            options: () =>
              Array.from(document.querySelectorAll("[class*='packsWrapper'] > div")).reduce((acc, node) => {
                const owned = node.querySelector("[class*='blookContainer'] > img");
                if (!owned) {
                  const img = node.querySelector("[class*='packImgContainer'] > img");
                  if (img) acc.push(img.alt);
                }
                return acc;
              }, []),
          },
          { name: "Amount", type: "number", min: 1, value: 1 },
          {
            name: "Show Unlocks",
            type: "options",
            options: [{ name: "Show Unlocks", value: true }, { name: "Don't Show Unlocks", value: false }],
          },
        ],
        run: async function (boxLabel, amount, showUnlocks) {
          const sn = stateNode();
          if (!sn) return;
          const prices = Array.from(document.querySelectorAll("[class*='packsWrapper'] > div")).reduce((acc, node) => {
            const owned = node.querySelector("[class*='blookContainer'] > img");
            if (!owned) {
              const img = node.querySelector("[class*='packImgContainer'] > img");
              const bottom = node.querySelector("[class*='packBottom']");
              if (img && bottom) acc[img.alt] = parseInt(bottom.textContent) || 0;
            }
            return acc;
          }, {});
          const key = String(boxLabel)
            .split(" ")
            .map((w) => w.charAt(0).toUpperCase() + w.slice(1).toLowerCase())
            .join(" ");
          const price = prices[key];
          if (!price) return alertViaFrame("alert", "I couldn't find that box!");
          const count = Math.min(Math.floor(sn.state.tokens / price), amount);
          if (count <= 0) return alertViaFrame("alert", "You do not have enough tokens!");

          const tally = {};
          const started = Date.now();
          for (let i = 0; i < count; i++) {
            await sn.buyPack(true, key);
            const got = sn.state.unlockedBlook;
            tally[got] = (tally[got] || 0) + 1;
            sn.setState({
              canOpen: true,
              currentPack: "",
              opening: showUnlocks,
              doneOpening: showUnlocks,
              openPack: showUnlocks,
            });
            clearTimeout(sn.canOpenTimeout);
          }
          alertViaFrame(
            "alert",
            "(" + (Date.now() - started) + "ms) Results: " +
              Object.entries(tally).map(([k, v]) => k + " " + v).join(" ")
          );
        },
      },
      {
        name: "Flood Game",
        description: "Joins a number of named clients to the current game",
        inputs: [
          { name: "Name", type: "text" },
          { name: "Amount", type: "number", min: 1, value: 1 },
          { name: "Blook", type: "options", options: BLOOK_NAMES },
          { name: "Banner", type: "options", options: BANNERS },
        ],
        run: async function (baseName, amount, blook, banner) {
          const sn = stateNode();
          if (!sn) return alertViaFrame("alert", "You must be in a game to use the flooder!");
          const liveApp = sn.props.liveGameController._liveApp;
          if (!liveApp) return alertViaFrame("alert", "You must be in a game to use the flooder!");

          const join = async (hostId, name) => {
            const res = await fetch("https://fb.blooket.com/c/firebase/join", {
              body: JSON.stringify({ id: hostId, name }),
              credentials: "include",
              method: "PUT",
            }).then((r) => r.json());
            if (!res.success) return alertViaFrame("alert", "Connect error: " + res.msg);
            const app = liveApp.initializeApp({
              apiKey: "AIzaSyCA-cTOnX19f6LFnDVVsHXya3k6ByP_MnU",
              authDomain: "blooket-2020.firebaseapp.com",
              projectId: "blooket-2020",
              storageBucket: "blooket-2020.appspot.com",
              messagingSenderId: "741533559105",
              appId: "1:741533559105:web:b8cbb10e6123f2913519c0",
              measurementId: "G-S3H5NGN10Z",
              databaseURL: res.fbShardURL,
            }, name);
            await app.auth().signInWithCustomToken(res.fbToken);
            await app.database().ref(hostId + "/c/" + name).set({ b: blook, bg: banner });
            log("Bot " + name + " joined!");
          };

          const hostId = sn.props.client.hostId;
          const total = parseInt(amount) || 0;
          if (!total) return alertViaFrame("alert", "You must use a valid number!");
          for (let i = 0; i < total; i++) {
            await join(hostId, String(baseName) + Math.floor(4000 * Math.random()));
          }
        },
      },
      {
        name: "Simulate Unlock",
        description: "Shows the unlock animation for a blook",
        inputs: [{ name: "Blook (case sensitive)", type: "text" }],
        run: function (unlockedBlook) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ loadingPack: false, openPack: true, unlockedBlook, newUnlock: true, canOpen: false });
          setTimeout(() => sn.setState({ canOpen: true }), 200);
        },
      },
      {
        name: "Simulate Pack",
        description: "Rolls a pack and shows the result",
        inputs: [
          {
            name: "Pack",
            type: "options",
            options: () =>
              Array.from(document.querySelector("[class*='packsWrapper']")?.children || []).map(
                (node) => node.children[0].children[0].alt
              ),
          },
        ],
        run: async function (packName) {
          if (window.location.pathname !== "/market") {
            return alertViaFrame("alert", "You must be on the market page to run this cheat!");
          }
          const sn = stateNode();
          if (!sn) return;
          const roll = (pack) =>
            new Promise((resolve) => {
              const originalMap = Array.prototype.map;
              let restored = false;
              const restore = () => {
                if (restored) return;
                restored = true;
                Array.prototype.map = originalMap;
              };
              Array.prototype.map = function () {
                if (typeof this[0]?.[1] === "number") {
                  const copy = originalMap.call(this, (v) => v);
                  restore();
                  resolve(copy);
                  return copy;
                }
                return originalMap.apply(this, arguments);
              };
              try {
                const probe = new sn.constructor();
                probe.state.currentPack = pack;
                probe.render();
              } catch (_) {
                /* render failed: weights stay null */
              } finally {
                restore();
                resolve(null);
              }
            });
          const weights = await roll(packName);
          if (!weights) return;
          const total = weights.reduce((a, b) => a + b[1], 0);
          const rand = Math.floor(Math.random() * total);
          let acc = 0;
          let pick = weights[0];
          for (const entry of weights) {
            acc += entry[1];
            if (rand < acc) { pick = entry; break; }
          }
          sn.setState({
            loadingPack: false,
            openPack: true,
            unlockedBlook: pick[0],
            newUnlock: true,
            canOpen: false,
          });
          setTimeout(() => sn.setState({ canOpen: true }), 200);
        },
      },
      {
        name: "Bypass Filter",
        description: "Copies soft-hyphen text that gets past the name filter",
        inputs: [{ name: "Text", type: "text" }],
        run: function (text) {
          const spaced = String(text).split("").map((c) => "\u00ad" + c).join("");
          const area = document.createElement("textarea");
          area.value = spaced;
          area.style.position = "fixed";
          area.style.top = "0";
          area.style.left = "0";
          area.style.opacity = "0";
          document.body.appendChild(area);
          area.select();
          document.execCommand("copy");
          area.remove();
          alertViaFrame("alert", "Bypassed text copied to clipboard!");
        },
      },
      {
        name: "Change Name Ingame",
        description: "Renames your client mid-game",
        inputs: [{ name: "New Name", type: "text" }],
        run: function (newName) {
          (async () => {
            const sn = stateNode();
            if (!sn) return;
            const res = await fetch("https://fb.blooket.com/c/firebase/join", {
              body: JSON.stringify({ id: sn.props.client.hostId, name: newName }),
              headers: { "Content-Type": "application/json" },
              method: "PUT",
              credentials: "include",
            }).then((r) => r.json());
            if (!res.success) return alertViaFrame("alert", "Error: " + res.msg);

            const oldName = sn.props.client.name;
            sn.props.client.name = newName;
            const data = await sn.props.liveGameController.getDatabaseVal("c/" + oldName);
            await sn.props.liveGameController.removeVal("c/" + oldName);
            await sn.props.liveGameController._liveApp.auth().signInWithCustomToken(res.fbToken);
            sn.props.liveGameController._liveApp.auth().onAuthStateChanged((user) => {
              if (user && user.uid.split(":")[1] === newName) {
                sn.props.liveGameController.setVal({ path: "c/" + newName, val: data });
              }
            });
            sn.setState({});
          })();
        },
      },
      {
        name: "Change Blook Ingame",
        description: "Swaps your blook mid-game",
        inputs: [{ name: "Blook", type: "options", options: BLOOK_NAMES }],
        run: function (blook) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.client.blook = blook;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/b",
            val: blook,
          });
        },
      },
      {
        name: "Set Blook Ad Text",
        description: "Puts repeated text in your blook slot on the lobby",
        inputs: [{ name: "Text", type: "text" }],
        run: function (text) {
          const sn = stateNode();
          if (!sn) return;
          const blob = Array(500).fill(text).join(" ");
          if (!sn.state.unlocks) sn.props.client.blook = blob;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/b",
            val: blob,
          });
        },
      },
      {
        name: "Get Daily Rewards",
        description: "Claims max daily tokens and xp",
        run: async function () {
          if (!location.href.includes("play.blooket.com")) {
            window.open("https://play.blooket.com/");
            return alertViaFrame("alert", "This cheat only works on play.blooket.com, opening a new tab.");
          }
          const setIds = ["5fac96fe2ca0da00042b018f", "600b1491d42a140004d5215a", "600b14d8d42a140004d52165"];
          const body = {
            gameMode: "Factory",
            questionSetId: setIds[Math.floor(setIds.length * Math.random())],
          };
          const { t } = await fetch("https://play.blooket.com/api/playersessions/solo", {
            body: JSON.stringify(body),
            credentials: "include",
            method: "POST",
          }).then((r) => r.json());
          await fetch("https://play.blooket.com/api/playersessions/landings", {
            body: JSON.stringify({ t }),
            credentials: "include",
            method: "POST",
          });
          await fetch("https://play.blooket.com/api/playersessions/questions?t=" + t, {
            credentials: "include",
          });
          await fetch("https://play.blooket.com/api/users/factorystats", {
            body: JSON.stringify({
              blookUsed: "Chick", t,
              cash: Math.floor(9e7 * Math.random()) + 1e7,
              correctAnswers: Math.floor(500 * Math.random()) + 500,
              upgrades: Math.floor(300 * Math.random()) + 300,
              mode: "Time-Solo", nameUsed: "You", place: 1, playersDefeated: 0,
            }),
            credentials: "include",
            method: "PUT",
          });
          const reward = await fetch("https://play.blooket.com/api/users/add-rewards", {
            body: JSON.stringify({ t, name: sn0Name(), addedTokens: 500, addedXp: 300 }),
            credentials: "include",
            method: "PUT",
          }).then((r) => r.json()).catch(() => null);
          if (reward) alertViaFrame("alert", "Added max tokens and xp, and got " + reward.dailyReward + " daily wheel tokens!");
          else alertViaFrame("alert", "There was an error when adding rewards.");
        },
      },
      {
        name: "Use any Blook",
        description: "Unlocks every blook for play",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          if (!(sn.state.unlocks || sn.state.blookData)) {
            return alertViaFrame("alert", "This must be run on the lobby or dashboard!");
          }
          if (sn.state.blookData) {
            const originalEntries = Object.entries;
            let patched = true;
            Object.entries = function (obj) {
              /* restore on the very first call no matter what the object
                 looks like, otherwise a miss leaves the patch installed
                 for the life of the page */
              if (patched) {
                patched = false;
                Object.entries = originalEntries;
                if (obj && obj.Chick) {
                  const data = {};
                  const sets = [];
                  for (const key of Object.keys(obj)) {
                    data[key] = sn.state.blookData[key] || 1;
                    const set = obj[key].set;
                    if (!sets.includes(set)) sets.push(set);
                  }
                  sn.setState({ blookData: data, allSets: sets });
                }
              }
              return originalEntries.apply(this, arguments);
            };
            try {
              sn.render();
            } finally {
              if (patched) Object.entries = originalEntries;
            }
          } else {
            sn.setState({ unlocks: { includes: () => 1 } });
          }
        },
      },
      {
        name: "Freeze Host",
        description: "Floods the host screen with a huge blook string",
        run: function () {
          const chars = ["\u2f9f", "\u4fff", "\u4f52", "\u0E47", "\u4FF1", "\u4FF2"];
          const sn = stateNode();
          if (!sn) return;
          const blob = new Array(3e6)
            .fill(0)
            .map(() => chars[Math.floor(Math.random() * chars.length)])
            .join("");
          sn.props.client.blook = blob;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/b",
            val: blob,
          });
        },
      },
      {
        name: "Remove all Taken Blooks",
        description: "Clears taken blooks so any can be picked. Lobby only.",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ takenBlooks: { includes: () => false } });
          const original = sn.setState.bind(sn);
          sn.setState = function (next, cb) {
            if (next && next.takenBlooks) return;
            original(next, cb);
          };
        },
      },
      {
        name: "Dynamic Player Count",
        description: "Live player count in the header",
        run: function () {
          (async () => {
            const sn = stateNode();
            if (!sn) return;
            const ref = await sn.props.liveGameController.getDatabaseRef("");
            ref.on("value", (snap) => {
              const head = document.querySelector("div[class*='headerTextCenter']");
              if (!head) return;
              const n = Object.keys(snap.val()?.c || {}).length;
              head.innerHTML = "Player Count | " + n + " / " + (sn.props.client.plus ? 300 : 60);
            });
          })();
        },
      },
      {
        name: "Every Answer Correct",
        description: "Marks every answer as correct",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          const fix = (q) => ({ ...q, correctAnswers: q.answers });
          if (sn.freeQuestions) sn.freeQuestions = sn.freeQuestions.map(fix);
          if (sn.questions) sn.questions = sn.questions.map(fix);
          if (sn.props.client.questions) sn.props.client.questions = sn.props.client.questions.map(fix);
        },
      },
      {
        name: "Remove Name Limit",
        description: "Raises the name input cap to 120",
        run: function () {
          const input = document.querySelector('input[class*="nameInput"]');
          if (!input) return;
          input.maxLength = 120;
          alertViaFrame("alert", "Removed name length limit");
        },
      },
      {
        name: "Remove Random Name",
        description: "Clears the generated name so you can type one",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ isRandom: false, client: { name: "" } });
          document.querySelector('[class*="nameInput"]')?.focus?.();
        },
      },
      {
        name: "Sell Cheap Duplicates",
        description: "Sells uncommon to epic dupes",
        run: function () {
          if (!confirmViaFrame("Are you sure you want to sell your uncommon to epic dupes?")) return;
          (async () => {
            const api = Object.values(webpackJsonp.push([
              [], { 1234: (e, t, a) => { t.webpack = a; } }, [["1234"]],
            ]).webpack.c).find((m) => m.exports?.a?.get)?.exports?.a;
            const seller = Object.values(webpackJsonp.push([
              [], { 1234: (e, t, a) => { t.webpack = a; } }, [["1234"]],
            ]).webpack.c).find((m) => m.exports?.a?.sellBlook)?.exports?.a?.sellBlook;
            if (!api || !seller) return alertViaFrame("alert", "Could not resolve the market API.");
            const { data } = await api.get("https://dashboard.blooket.com/api/users");
            const rarities = Object.values(webpackJsonp.push([
              [], { 1234: (e, t, a) => { t.webpack = a; } }, [["1234"]],
            ]).webpack.c).find((m) => m.exports?.a?.Chick)?.exports?.a || {};
            const targets = Object.entries(data.unlocks || {}).filter(([name, n]) => {
              const rarity = rarities[name]?.rarity;
              return n > 1 && !["Legendary", "Chroma", "Mystical"].includes(rarity);
            });
            const started = Date.now();
            for (const [name, n] of targets) {
              await seller({ blook: name, numToSell: n - 1 });
            }
            alertViaFrame("alert", "(" + (Date.now() - started) + "ms) Results: " +
              targets.map(([n, c]) => n + " " + (c - 1)).join(" "));
          })().catch(() => alertViaFrame("alert", "There was an error reading user data!"));
        },
      },
    ],

    host: [
      {
        name: "Host Any Gamemode",
        description: "Swap the selected gamemode on the host settings page",
        inputs: [{
          name: "Gamemode",
          type: "options",
          options: ["Racing", "Classic", "Factory", "Cafe", "Defense2", "Defense", "Royale",
            "Gold", "Brawl", "Hack", "Pirate", "Fish", "Dino", "Toy", "Rush"],
        }],
        run: function (mode) {
          if (location.pathname !== "/host/settings") {
            return alertViaFrame("alert", "Run this script on the host settings page");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ settings: { ...sn.state.settings, type: mode } });
        },
      },
      {
        name: "Freeze Timer",
        description: "Stops the host timer in-game",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          clearInterval(sn.timerInterval);
          sn.timerInterval = setInterval(() => sn.getClients?.(false), 4000);
        },
      },
      {
        name: "Realtime Updates",
        description: "Leaderboard refreshes in real time",
        run: async function () {
          const sn = stateNode();
          if (!sn) return;
          (await sn.props.liveGameController.getDatabaseRef("")).on("value", () => sn.getClients?.(false));
        },
      },
      {
        name: "Remove Host Time Limit",
        description: "Lets you set an unbounded question amount",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.onAmountUpdate = function (ev) {
            const settings = sn.state.settings;
            settings.amount = parseInt(ev.target.value);
            sn.setState({ settings });
          };
        },
      },
      {
        name: "Free Player Slots",
        description: "Blocks idle clients to free up slots",
        run: async function () {
          const sn = stateNode();
          if (!sn) return;
          const players = await sn.props.liveGameController.getDatabaseVal("c");
          if (!sn.state.blockedUsers) sn.state.blockedUsers = [];
          let freed = 0;
          for (const name of Object.keys(players || {})) {
            if (sn.state.blockedUsers.includes(name)) continue;
            const res = await fetch("https://fb.blooket.com/c/firebase/block", {
              headers: { "Content-Type": "application/json" },
              method: "POST",
              body: JSON.stringify({ g: sn.props.host.id, u: name }),
              credentials: "include",
            });
            if (res.status !== 200) continue;
            sn.state.blockedUsers.push(name);
            freed++;
            if (freed % 15 === 0) await new Promise((r) => setTimeout(r, 600));
            log("Freed user: " + name);
          }
          alertViaFrame("alert", "Freed slots: " + freed);
        },
      },
      {
        name: "Kick All Players",
        description: "Removes every client from your game",
        run: async function () {
          const sn = stateNode();
          if (!sn) return;
          const db = await sn.props.liveGameController.getDatabaseVal("");
          const blocked = Object.keys(db.c || {}).reduce((acc, name) => {
            acc[name] = 1;
            return acc;
          }, db.bu || {});
          sn.props.liveGameController.setVal({ path: "bu", val: blocked });
          sn.props.liveGameController.setVal({ path: "c", val: {} });
        },
      },
      {
        name: "Enable Mobile Hosting",
        description: "Rewrites the viewport so hosting works on phones",
        run: function () {
          document.querySelector('meta[name="viewport"]')?.remove();
          const meta = document.createElement("meta");
          meta.name = "viewport";
          meta.content = "width=1280, initial-scale=1";
          document.head.appendChild(meta);
        },
      },
    ],
  };

  /* helpers referenced by the registry above */
  const confirmViaFrame = (msg) => {
    const frame = document.createElement("iframe");
    document.body.appendChild(frame);
    const fn = frame.contentWindow.confirm.bind(window);
    frame.remove();
    return fn(msg);
  };
  const sn0Name = () => {
    const sn = stateNode();
    return sn ? sn.props.client.name : "";
  };

  /* ---------------------------------------------------------------------
     11. game modules
     --------------------------------------------------------------------- */
  Object.assign(C, {
    gold: [
      {
        name: "Always Triple",
        description: "Every prize becomes triple gold",
        type: "toggle", enabled: false, data: null,
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn._choosePrize = sn._choosePrize || sn.choosePrize;
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            sn.choosePrize = sn._choosePrize;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            sn.choosePrize = function (i) {
              sn.state.choices[i] = { type: "multiply", val: 3, text: "Triple Gold!", blook: "Unicorn" };
              sn._choosePrize(i);
            };
          }, 50);
        },
      },
      {
        name: "Always Quintuple",
        description: "Every prize becomes quintuple gold",
        type: "toggle", enabled: false, data: null,
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn._choosePrize = sn._choosePrize || sn.choosePrize;
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            sn.choosePrize = sn._choosePrize;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            sn.choosePrize = function (i) {
              sn.state.choices[i] = { type: "multiply", val: 5, text: "Quintuple Gold!", blook: "Ice Elemental" };
              sn._choosePrize(i);
            };
          }, 50);
        },
      },
      {
        name: "Chest ESP",
        description: "Labels what each chest gives",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            document.querySelectorAll(".eesa-esp").forEach((n) => n.remove());
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "prize") return;
            (sn.state.choices || []).forEach((choice, i) => {
              const chest = document.querySelector("div[class*='choice" + (i + 1) + "']");
              if (!chest || chest.querySelector(".eesa-esp")) return;
              const tag = document.createElement("div");
              tag.className = "eesa-esp";
              tag.style.color = "white";
              tag.style.fontFamily = "Eczar";
              tag.style.fontSize = "2em";
              tag.style.display = "flex";
              tag.style.justifyContent = "center";
              tag.style.transform = "translateY(200px)";
              tag.innerText = choice.text;
              chest.append(tag);
            });
          }, 50);
        },
      },
      {
        name: "Auto Choose",
        description: "Picks the highest value chest",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "prize") return;
            sn.props.liveGameController.getDatabaseVal("c", (players) => {
              if (!players) return;
              let richest = 0;
              for (const [name, val] of Object.entries(players)) {
                const theirGold = val && typeof val === "object" ? val.g || 0 : Number(val) || 0;
                if (name !== sn.props.client.name && theirGold > richest) richest = theirGold;
              }
              let best = 0, index = -1;
              (sn.state.choices || []).forEach((choice, i) => {
                let value = sn.state.gold;
                if (choice.type === "gold") value = sn.state.gold + (choice.val || 0);
                else if (choice.type === "multiply" || choice.type === "divide") value = Math.round(sn.state.gold * choice.val) || sn.state.gold;
                else if (choice.type === "swap") value = richest || sn.state.gold;
                else if (choice.type === "take") value = sn.state.gold + (richest * choice.val || 0);
                if (value > best) { best = value; index = i + 1; }
              });
              document.querySelector("div[class*='choice" + index + "']")?.click();
            });
          }, 50);
        },
      },
      {
        name: "Set Gold",
        description: "Sets your gold",
        inputs: [{ name: "Gold", type: "number", min: 0, value: 0 }],
        run: function (amount) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ gold: amount, gold2: amount });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, g: amount },
          });
        },
      },
      {
        name: "Swap Gold",
        description: "Takes another player's gold and gives them yours",
        inputs: [{
          name: "Player", type: "options",
          options: () => new Promise((res) => {
            const sn = stateNode();
            if (!sn || !sn.props.liveGameController._liveApp) return res([]);
            sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
          }),
        }],
        run: function (player) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.getDatabaseVal("c", (all) => {
            if (!all || !all[player]) return;
            const theirs = all[player].g;
            sn.props.liveGameController.setVal({
              path: "c/" + sn.props.client.name,
              val: { b: sn.props.client.blook, g: theirs, tat: player + ":swap:" + sn.state.gold },
            });
            sn.setState({ gold: theirs, gold2: theirs });
          });
        },
      },
      {
        name: "Set Player's Gold",
        description: "Pushes a gold value onto another player",
        inputs: [
          {
            name: "Player", type: "options",
            options: () => new Promise((res) => {
              const sn = stateNode();
              if (!sn || !sn.props.liveGameController._liveApp) return res([]);
              sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
            }),
          },
          { name: "Amount", type: "text" },
        ],
        run: function (player, amount) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/tat",
            val: player + ":swap:" + amount,
          });
        },
      },
      {
        name: "Crash Host (Gold)",
        description: "Sends the gold-mode crash key",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/g/t",
            val: "t",
          });
        },
      },
    ],

    crypto: [
      {
        name: "Choice ESP",
        description: "Shows what each choice gives",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            document.querySelectorAll(".eesa-esp").forEach((n) => n.remove());
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || !sn.state.choices || !sn.state.choices[0]) return;
            const box = document.querySelector("[class^=styles__feedbackContainer___]");
            if (!box || box.children.length > 4) return;
            const tag = document.createElement("div");
            tag.className = "eesa-esp";
            tag.style.color = "white";
            tag.style.fontFamily = "Inconsolata,Helvetica,monospace,sans-serif";
            tag.style.fontSize = "2em";
            tag.style.display = "flex";
            tag.style.justifyContent = "center";
            tag.style.marginTop = "675px";
            tag.innerText = sn.state.choices[0].text;
            box.append(tag);
          }, 50);
        },
      },
      {
        name: "Password ESP",
        description: "Highlights wrong passwords",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "hack") return;
            document.querySelectorAll('[role="button"]._button_mrhfb_157').forEach((btn) => {
              if (btn.textContent.trim() !== String(sn.state.correctPassword).trim()) {
                btn.style.outlineColor = "rgba(255, 64, 64, 0.8)";
                btn.style.backgroundColor = "rgba(255, 64, 64, 0.8)";
                btn.style.textShadow = "0 0 1px #f33";
              } else {
                btn.style.outlineColor = "";
                btn.style.backgroundColor = "";
                btn.style.textShadow = "";
              }
            });
          }, 50);
        },
      },
      {
        name: "Auto Guess",
        description: "Clicks the correct password",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "hack") return;
            const target = Array.from(document.querySelectorAll("div"))
              .find((d) => d.innerHTML === sn.state.correctPassword);
            target?.click();
          }, 50);
        },
      },
      {
        name: "Set Crypto",
        description: "Sets your crypto balance",
        inputs: [{ name: "Amount", type: "number", min: 0, value: 0 }],
        run: function (amount) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ crypto: amount, crypto2: amount });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/cr",
            val: amount,
          });
        },
      },
      {
        name: "Set Password",
        description: "Sets your hacking password",
        inputs: [{ name: "Custom Password", type: "text" }],
        run: function (pw) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ password: pw });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/p",
            val: pw,
          });
        },
      },
      {
        name: "Get Player's Password",
        description: "Shows another player's password",
        inputs: [{
          name: "Player", type: "options",
          options: () => new Promise((res) => {
            const sn = stateNode();
            if (!sn || !sn.props.liveGameController._liveApp) return res([]);
            sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
          }),
        }],
        run: function (player) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.getDatabaseVal("c", (all) => {
            alertViaFrame("alert", all && all[player] ? all[player].p : "Player not found");
          });
        },
      },
      {
        name: "Steal Player's Crypto",
        description: "Takes another player's crypto",
        inputs: [{
          name: "Player", type: "options",
          options: () => new Promise((res) => {
            const sn = stateNode();
            if (!sn || !sn.props.liveGameController._liveApp) return res([]);
            sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
          }),
        }],
        run: function (player) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.getDatabaseVal("c", (all) => {
            if (!all) return;
            const match = Object.keys(all).find((k) => k.toLowerCase() === String(player).toLowerCase());
            if (!match) return;
            const theirs = all[match].cr || 0;
            sn.setState({ crypto: sn.state.crypto + theirs, crypto2: sn.state.crypto + theirs });
            sn.props.liveGameController.setVal({
              path: "c/" + sn.props.client.name,
              val: {
                b: sn.props.client.blook,
                p: sn.state.password,
                cr: sn.state.crypto + theirs,
                tat: match + ":" + theirs,
              },
            });
          });
        },
      },
      {
        name: "Set Host Screen Green",
        description: "Fills the host screen with text",
        type: "toggle", enabled: false, data: null,
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            sn.props.liveGameController.setVal({ path: "c/" + sn.props.client.name + "/cr", val: "" });
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            sn.props.liveGameController.setVal({
              path: "c/" + sn.props.client.name + "/cr",
              val: "9999999999999999999999999999999999999999999999" +
                new Array(999).fill("\u0E47".repeat(70)).join(" "),
            });
          }, 25);
        },
      },
      {
        name: "Set Host Screen Text",
        description: "Fills the host screen with your text",
        inputs: [{ name: "Text", type: "text" }],
        run: function (text) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/cr",
            val: "9999999999999999999999999999999999999999999999" + new Array(999).fill(text).join(" "),
          });
        },
      },
      {
        name: "Crash Host (Crypto)",
        description: "Sends the crypto-mode crash key",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/cr/t",
            val: "t",
          });
        },
      },
    ],

    cafe: [
      {
        name: "Max Items",
        description: "Sets shop stock to 5. Shop only.",
        run: function () {
          if (window.location.pathname !== "/cafe/shop") {
            return alertViaFrame("alert", "This can only be run in the shop");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ items: Object.fromEntries(Object.keys(sn.state.items).map((k) => [k, 5])) });
        },
      },
      {
        name: "Reset Abilities",
        description: "Refills shop abilities. Shop only.",
        run: function () {
          if (window.location.pathname !== "/cafe/shop") {
            return alertViaFrame("alert", "This can only be run in the shop");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ abilities: Object.fromEntries(Object.keys(sn.state.abilities).map((k) => [k, 5])) });
        },
      },
      {
        name: "Remove Customers",
        description: "Skips every waiting customer",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.state.customers.forEach((c, i) => {
            if (Object.keys(c).length) sn.removeCustomer(i, true);
          });
        },
      },
      {
        name: "Stock Food",
        description: "Stocks all food to 99 at level 5",
        run: function () {
          if (window.location.pathname !== "/cafe") {
            return alertViaFrame("alert", "This can't be run in the shop");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ foods: sn.state.foods.map((f) => ({ ...f, stock: 99, level: 5 })) });
        },
      },
      {
        name: "Set Cash",
        description: "Sets cafe cash",
        inputs: [{ name: "Amount", type: "number", min: 0, value: 0 }],
        run: function (amount) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ cafeCash: amount });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, ca: amount },
          });
        },
      },
      {
        name: "Tax Player",
        description: "Forces a tax event on another player",
        inputs: [{ name: "Player's Name", type: "text" }],
        run: function (player) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/tat",
            val: player + ":tax",
          });
        },
      },
    ],

    dinos: [
      {
        name: "Auto Choose",
        description: "Picks the best rock every excavate",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "excavate") return;
            const choices = sn.state.choices;
            if (!choices || !choices.length) return;
            let best = 0, index = -1;
            choices.forEach((c, i) => {
              const value = (c.type === "fossil"
                ? sn.state.fossils + c.val * sn.state.fossilMult
                : sn.state.fossils * c.val) || 0;
              if (c.type !== "mult" && value > best) { best = value; index = i + 1; }
            });
            if (index > 0) {
              document.querySelector('div[class*=rockRow] > div[role="button"]:nth-child(' + index + ')')?.click();
            }
          }, 50);
        },
      },
      {
        name: "Rock ESP",
        description: "Labels the value under each rock",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            document.querySelectorAll(".eesa-esp").forEach((n) => n.remove());
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || !sn.state.choices) return;
            const row = document.querySelector('[class*="rockButton"]')?.parentElement;
            if (!row) return;
            Array.from(row.children).forEach((cell, i) => {
              const c = sn.state.choices[i];
              if (!c) return;
              cell.querySelector(".eesa-esp")?.remove();
              const tag = document.createElement("div");
              tag.className = "eesa-esp";
              tag.style.color = "white";
              tag.style.fontFamily = "Macondo";
              tag.style.fontSize = "1em";
              tag.style.display = "flex";
              tag.style.justifyContent = "center";
              tag.style.transform = "translateY(25px)";
              tag.innerText = c.type === "fossil"
                ? "+" + numberFmt(Math.round(c.val * sn.state.fossilMult)) + " Fossils"
                : "x" + c.val + " Per Excavation";
              cell.append(tag);
            });
          }, 50);
        },
      },
      {
        name: "Set Fossils",
        description: "Sets your fossil count",
        inputs: [{ name: "Fossils", type: "number", min: 0, value: 0 }],
        run: function (amount) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ fossils: amount });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, f: amount, ic: sn.state.isCheating },
          });
        },
      },
      {
        name: "Set Multiplier",
        description: "Sets the fossil multiplier",
        inputs: [{ name: "Multiplier", type: "number", min: 1, value: 1 }],
        run: function (mult) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ fossilMult: mult });
        },
      },
      {
        name: "Stop Cheating",
        description: "Clears your cheating flag",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ isCheating: false });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/ic",
            val: false,
          });
        },
      },
      {
        name: "Investigate ESP",
        description: "Colours the investigate screen by cheating flag",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.getDatabaseVal("c", (players) => {
            if (!players) return;
            document.querySelectorAll("[class*='playerContainer']").forEach((node) => {
              const name = Object.values(node)?.[0]?.key;
              if (!name) return;
              node.style.color = players[name]?.ic ? "#ff0000" : "#00ff00";
            });
          });
        },
      },
      {
        name: "Crash Host (Dino)",
        description: "Sends the dino-mode crash key",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/f/t",
            val: "t",
          });
        },
      },
    ],

    defense: [
      {
        name: "Max Tower Stats",
        description: "Buffs every placed tower",
        run: function () {
          const sn = stateNode();
          if (!sn || !sn.towers) return;
          sn.towers.forEach((t) => {
            t.range = 100;
            t.fullCd = t.cd = 0;
            t.damage = 1e6;
          });
        },
      },
      {
        name: "Remove Obstacles",
        description: "Clears the tile map so towers fit anywhere",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.tiles = sn.tiles.map((row) => row.fill(0));
        },
      },
      {
        name: "Remove Enemies",
        description: "Wipes current and queued enemies",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.enemies = sn.futureEnemies = [];
        },
      },
      {
        name: "Remove Ducks",
        description: "Clears ducks from the map",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.ducks.forEach((d) => { sn.tiles[d.y][d.x] = 0; });
          sn.ducks.length = 0;
        },
      },
      {
        name: "Set Damage",
        description: "Sets your base damage",
        inputs: [{ name: "Damage", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (sn) sn.dmg = v;
        },
      },
      {
        name: "Set Round",
        description: "Sets the current round",
        inputs: [{ name: "Round", type: "number", min: 1, value: 1 }],
        run: function (v) {
          const sn = stateNode();
          if (sn) sn.setState({ round: v });
        },
      },
      {
        name: "Set Tokens",
        description: "Sets your token count",
        inputs: [{ name: "Tokens", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (sn) sn.setState({ tokens: v });
        },
      },
      {
        name: "Crash Host (Defense)",
        description: "Sends the defense crash key",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/d/t",
            val: "t",
          });
        },
      },
    ],

    defense2: [
      {
        name: "Max Tower Stats",
        description: "Buffs every placed tower",
        run: function () {
          const sn = stateNode();
          if (!sn || !sn.state.towers) return;
          sn.state.towers.forEach((t) => {
            t.stats.dmg = 1e6;
            t.stats.fireRate = 50;
            t.stats.ghostDetect = true;
            t.stats.maxTargets = 1e6;
            if (t.stats.numProjectiles) t.stats.numProjectiles = 100;
            t.stats.range = 100;
            if (t.stats.auraBuffs) {
              for (const k in t.stats.auraBuffs) t.stats.auraBuffs[k] *= 100;
            }
          });
        },
      },
      {
        name: "Kill Enemies",
        description: "Clears the enemy queue and damages everything on screen",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.game.current.scene.scenes[0].enemyQueue.length = 0;
          sn.game.current.scene.scenes[0].physics.world.bodies.entries.forEach((b) => {
            b?.gameObject?.receiveDamage?.(b.gameObject.hp, 1);
          });
        },
      },
      {
        name: "Set Coins",
        description: "Sets your coins",
        inputs: [{ name: "Coins", type: "number", min: 0, value: 0 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ coins: v }); },
      },
      {
        name: "Set Health",
        description: "Sets your health",
        inputs: [{ name: "Health", type: "number", min: 0, value: 100 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ health: v }); },
      },
      {
        name: "Set Round",
        description: "Sets the current round",
        inputs: [{ name: "Round", type: "number", min: 1, value: 1 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ round: v }); },
      },
    ],
  });

  Object.assign(C, {
    factory: [
      {
        name: "Choose Blook",
        description: "Adds a blook of your choice to the board",
        inputs: [{
          name: "Blook", type: "options",
          options: FACTORY_BLOOKS.map((b) => ({ name: b.name, value: JSON.stringify(b) })),
        }],
        run: function (packed) {
          const sn = stateNode();
          if (!sn) return;
          if (sn.state.blooks.length >= 10) alertViaFrame("alert", "Choose a blook to replace");
          sn.chooseBlook(JSON.parse(packed));
        },
      },
      {
        name: "Free Upgrades",
        description: "Zeroes upgrade prices on all current blooks",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState((prev) => ({
            ...prev,
            blooks: prev.blooks.map((b) => ({ ...b, price: [0, 0, 0, 0] })),
          }));
        },
      },
      {
        name: "Max Blooks",
        description: "Sets every blook to level 4",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.state.blooks.forEach((b) => { b.level = 4; });
        },
      },
      {
        name: "Set All MegaBot",
        description: "Fills all ten slots with maxed Mega Bots",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          const mega = FACTORY_BLOOKS.find((b) => b.name === "Mega Bot");
          sn.setState({
            blooks: Array(10).fill({
              ...mega, active: false, level: 4, bonus: 5.5,
            }),
          });
        },
      },
      {
        name: "Set Cash",
        description: "Sets your cash",
        inputs: [{ name: "Cash", type: "number", min: 0, value: 0 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ cash: v }); },
      },
      {
        name: "Remove Glitches",
        description: "Clears all incoming glitch effects",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({
            bits: 0, ads: [], hazards: [], color: "", lol: false, joke: false,
            slow: false, dance: false, glitch: "", glitcherName: "", glitcherBlook: "",
          });
          ["adTimeout", "nightTimeout", "glitchTimeout", "lolTimeout", "jokeTimeout",
           "slowTimeout", "danceTimeout", "nameTimeout"].forEach((k) => clearTimeout(sn[k]));
          clearInterval(sn.hazardInterval);
        },
      },
      {
        name: "Send Glitch",
        description: "Sends a glitch to everyone else",
        inputs: [{
          name: "Glitch", type: "options",
          options: Object.entries({
            lb: "Lunch Break", as: "Ad Spam", e37: "Error 37", nt: "Night Time",
            lo: "#LOL", j: "Jokester", sm: "Slow Mo", dp: "Dance Party",
            v: "Vortex", r: "Reverse", f: "Flip", m: "Micro",
          }).map(([value, name]) => ({ name, value })),
        }],
        run: function (glitch) {
          const sn = stateNode();
          if (!sn) return;
          sn.safe = true;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/tat",
            val: glitch,
          });
        },
      },
    ],

    fishing: [
      {
        name: "Always Frenzy",
        description: "Puts everyone into frenzy permanently",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn) return;
            sn.props.liveGameController.setVal({
              path: "c/" + sn.props.client.name,
              val: { b: sn.props.client.blook, w: sn.state.weight, f: "Frenzy", s: true },
            });
          }, 50);
        },
      },
      {
        name: "Client Sided Frenzy",
        description: "Frenzy for your screen only",
        type: "toggle", enabled: false,
        run: function () {
          const sn = stateNode();
          if (!sn) {
            this.enabled = false;
            return;
          }
          /* renderPanel flips enabled before calling run, so trust the value */
          sn.setState({ isFrenzy: this.enabled });
        },
      },
      {
        name: "Remove Distractions",
        description: "Clears incoming distractions",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (sn) sn.setState({ party: "" });
          }, 50);
        },
      },
      {
        name: "Send Distraction",
        description: "Sends a distraction to everyone",
        inputs: [{
          name: "Distraction", type: "options",
          options: ["Crab", "Jellyfish", "Frog", "Pufferfish", "Octopus", "Narwhal", "Megalodon", "Blobfish", "Baby Shark"],
        }],
        run: function (kind) {
          const sn = stateNode();
          if (!sn) return;
          sn.safe = true;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, w: sn.state.weight, f: kind, s: true },
          });
        },
      },
      {
        name: "Set Lure",
        description: "Sets your lure level (1 to 5)",
        inputs: [{ name: "Lure (1-5)", type: "number", min: 1, max: 5, value: 5 }],
        run: function (lure) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ lure: Math.max(Math.min(lure - 1, 4), 0) });
        },
      },
      {
        name: "Set Weight",
        description: "Sets your reported weight",
        inputs: [{ name: "Weight", type: "number", min: 0, value: 0 }],
        run: function (weight) {
          const sn = stateNode();
          if (!sn) return;
          const distractions = ["Crab", "Jellyfish", "Frog", "Pufferfish", "Octopus", "Narwhal", "Megalodon", "Blobfish", "Baby Shark"];
          sn.setState({ weight, weight2: weight });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: {
              b: sn.props.client.blook,
              w: weight,
              f: distractions[Math.floor(distractions.length * Math.random())],
            },
          });
        },
      },
    ],

    flappy: [
      {
        name: "Toggle Ghost",
        description: "Passes through pipes",
        type: "toggle", enabled: false,
        run: function () {
          const scene = Object.values(document.querySelector("#phaser-bouncy"))[0]
            ?.return?.updateQueue?.lastEffect?.deps?.[0]?.current?.config?.sceneConfig;
          if (!scene) {
            this.enabled = false;
            return;
          }
          for (const body of scene.physics.world.bodies.entries) {
            if (!body.gameObject?.frame?.texture?.key?.startsWith("blook")) continue;
            body.checkCollision.none = this.enabled;
            body.gameObject.setAlpha(this.enabled ? 0.5 : 1);
            break;
          }
        },
      },
      {
        name: "Set Score",
        description: "Sets the flappy score",
        inputs: [{ name: "Score", type: "number", min: 0, value: 0 }],
        run: function (score) {
          const setter = Object.values(document.querySelector("#phaser-bouncy"))[0]
            ?.return?.updateQueue?.lastEffect?.deps?.[1];
          if (setter) setter(score || 0);
        },
      },
      {
        name: "Change Settings",
        description: "Tunes gravity, speed and flap power",
        inputs: [
          { name: "Bird Gravity", type: "number", value: 800 },
          { name: "Bird Speed", type: "number", value: 125 },
          { name: "Bird Flap Power", type: "number", value: 300 },
        ],
        run: function (gravity, speed, flap) {
          const scene = Object.values(document.querySelector("#phaser-bouncy"))[0]
            ?.return?.updateQueue?.lastEffect?.deps?.[0]?.current?.config?.sceneConfig;
          if (!scene) return;
          scene.birdGravity = gravity;
          scene.birdSpeed = speed;
          scene.birdFlapPower = flap;
          scene.flap = function () {
            if (!this.isStarted) {
              this.bird.body.gravity.y = this.birdGravity;
              this.pipeGroup.setVelocityX(-this.birdSpeed);
              this.groundGroup.setVelocityX(-this.birdSpeed);
              this.isStarted = true;
            }
            this.bird.body.velocity.y = -this.birdFlapPower;
          };
          scene.input._events.pointerdown = [];
          scene.create();
          scene.input.keyboard.addKey("SPACE").on("down", () => scene.flap.call(scene));
        },
      },
    ],

    kingdom: [
      {
        name: "Max Stats",
        description: "Sets all resources to 100",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ materials: 100, people: 100, happiness: 100, gold: 100 });
        },
      },
      {
        name: "Disable Tax Toucan",
        description: "Stops the tax event",
        run: function () {
          const sn = stateNode();
          if (sn) sn.taxCounter = Number.MAX_VALUE;
        },
      },
      {
        name: "Set Guests",
        description: "Sets your guest score",
        inputs: [{ name: "Guests", type: "number", min: 0, value: 0 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ guestScore: v }); },
      },
      {
        name: "Skip Guest",
        description: "Moves to the next guest",
        run: function () { const sn = stateNode(); if (sn) sn.nextGuest(); },
      },
    ],

    racing: [
      {
        name: "Instant Win",
        description: "Fills your race progress and answers",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ progress: sn.state.goalAmount }, () => {
            try { answerContainerClick(sn); } catch (_) {}
          });
        },
      },
      {
        name: "Set Questions",
        description: "Sets how many questions remain",
        inputs: [{ name: "Questions", type: "number", min: 0, value: 0 }],
        run: function (left) {
          const sn = stateNode();
          if (!sn) return;
          const progress = sn.props.client.amount - left;
          sn.setState({ progress });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, pr: progress },
          });
        },
      },
      {
        name: "Attack Player",
        description: "Sends a chosen attack to a player",
        inputs: [
          {
            name: "Player", type: "options",
            options: () => new Promise((res) => {
              const sn = stateNode();
              if (!sn || !sn.props.liveGameController._liveApp) return res([]);
              sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
            }),
          },
          {
            name: "Attack", type: "options",
            options: Object.entries({
              "Woosh(-1)": "wind", "Rocket(-1)": "rocket", "Fire(-3)": "fire", Freeze: "freeze",
            }).map(([name, value]) => ({ name, value })),
          },
        ],
        run: function (player, attack) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/tat",
            val: player + ":" + attack,
          });
        },
      },
    ],

    royale: [
      {
        name: "Auto Answer (Toggle)",
        description: "Answers every question correctly",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || !sn.props.client.question) return;
            sn.onAnswer?.(true, sn.props.client.question.correctAnswers[0]);
          }, 50);
        },
      },
      {
        name: "Auto Answer",
        description: "Answers once with a chosen reaction time",
        inputs: [{ name: "Time (ms)", type: "number", min: 0, max: 20000, value: 0 }],
        run: function (delay) {
          const sn = stateNode();
          if (!sn || !sn.props.client.question) return;
          sn.startTime = performance.now() - delay;
          sn.onAnswer?.(true, sn.props.client.question.correctAnswers[0]);
        },
      },
    ],

    rush: [
      {
        name: "Set Blooks",
        description: "Sets your blook count",
        inputs: [{ name: "Blooks", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ numBlooks: v });
          sn.props.liveGameController.setVal({
            path: (sn.isTeam ? "a/" : "c/") + sn.props.client.name + "/bs",
            val: v,
          });
        },
      },
      {
        name: "Set Defense",
        description: "Sets your defense, max 4",
        inputs: [{ name: "Defense (max 4)", type: "number", min: 0, max: 4, value: 4 }],
        run: function (v) {
          const sn = stateNode();
          if (!sn) return;
          const capped = Math.min(v, 4);
          sn.setState({ numDefense: capped });
          sn.props.liveGameController.setVal({
            path: (sn.isTeam ? "a/" : "c/") + sn.props.client.name + "/d",
            val: capped,
          });
        },
      },
    ],

    brawl: [
      {
        name: "Invincibility",
        description: "Ignores all incoming collisions",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.game.current.scene.scenes[0].physics.world.colliders._active
            .filter((c) => c.callbackContext?.toString().includes("invulnerableTime"))
            .forEach((c) => { c.collideCallback = () => {}; });
        },
      },
      {
        name: "Kill Enemies",
        description: "Damages every enemy on screen",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.game.current.scene.scenes[0].physics.world.bodies.entries.forEach((b) => {
            b?.gameObject?.receiveDamage?.(b.gameObject.hp, 1);
          });
        },
      },
      {
        name: "Remove Obstacles",
        description: "Deletes rocks and blockers",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.game.current.scene.scenes[0].physics.world.bodies.entries.forEach((b) => {
            try {
              if (b.gameObject.frame.texture.key.includes("obstacle")) b.gameObject.destroy();
            } catch (_) {}
          });
        },
      },
      {
        name: "Set XP",
        description: "Sets your xp",
        inputs: [{ name: "XP", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ xp: v, totalXp: v });
          sn.xp = v;
          sn.totalXp = v;
          sn.props?.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, xp: v },
          });
        },
      },
      {
        name: "Reset Health",
        description: "Respawns you with brief invincibility",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.game.current.scene.scenes[0].game.events._events.respawn.fn();
        },
      },
    ],

    workshop: [
      {
        name: "Set Toys",
        description: "Sets your toy count",
        inputs: [{ name: "Toys", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ toys: v });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, t: v },
          });
        },
      },
      {
        name: "Set Toys Per Question",
        description: "Sets toys awarded per question",
        inputs: [{ name: "Toys Per Question", type: "number", min: 0, value: 0 }],
        run: function (v) { const sn = stateNode(); if (sn) sn.setState({ toysPerQ: v }); },
      },
      {
        name: "Remove Distractions",
        description: "Clears every weather effect",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({
            fog: false, dusk: false, wind: false, plow: false, blizzard: false,
            force: false, canada: false, trees: Array(10).fill(false),
          });
        },
      },
      {
        name: "Send Distraction",
        description: "Sends a distraction to everyone else",
        inputs: [{
          name: "Distraction", type: "options",
          options: Object.entries({
            c: "Oh Canada", b: "Blizzard", f: "Fog Spell", d: "Dark & Dusk",
            w: "Howling Wind", g: "Gift Time!", t: "TREES", s: "Snow Plow", fr: "Use The Force",
          }).map(([value, name]) => ({ name, value })),
        }],
        run: function (kind) {
          const sn = stateNode();
          if (!sn) return;
          sn.safe = true;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/tat",
            val: kind,
          });
        },
      },
    ],

    voyage: [
      {
        name: "Max Levels",
        description: "Maxes every island and the boat",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ islandLevels: Array(sn.state.islandLevels.length).fill(5) }, sn.updateBoatLevel);
        },
      },
      {
        name: "Set Doubloons",
        description: "Sets your doubloon count",
        inputs: [{ name: "Amount", type: "number", min: 0, value: 0 }],
        run: function (v) {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({ doubloons: v });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/d",
            val: v,
          });
        },
      },
      {
        name: "Heist ESP",
        description: "Shows what is under each chest during a heist",
        type: "toggle", enabled: false, data: null,
        run: function () {
          if (this.enabled) {
            this.enabled = false;
            clearInterval(this.data);
            this.data = null;
            document.querySelectorAll(".eesa-esp").forEach((n) => n.remove());
            return;
          }
          this.enabled = true;
          this.data = setInterval(() => {
            const sn = stateNode();
            if (!sn || sn.state.stage !== "heist") return;
            const modal = document.querySelector("[class*=modal]");
            if (!modal) return;
            const images = Array.from(document.querySelector("[class*=prizesList]")?.children || [])
              .slice(1, 4)
              .map((n) => n.querySelector("img")?.src);
            const mapping = Object.values(modal)[0]?.return?.memoizedState?.memoizedState;
            if (!mapping) return;
            document.querySelectorAll("[class*=boxContent] > div").forEach((n) => n.remove());
            const opened = Object.values(modal)[0]?.return?.memoizedState?.next?.next?.memoizedState || [];
            Array.from(document.querySelector("[class*=chestsWrapper]")?.children || []).forEach((container, i) => {
              const box = container.firstChild.firstChild;
              if (opened.includes(i)) { box.style.opacity = ""; return; }
              box.style.opacity = "0.5";
              const tag = document.createElement("div");
              tag.className = "eesa-esp";
              tag.innerHTML = "<img src='" + images[2 - mapping[i]] + "' style='max-width:75%;max-height:75%'>";
              tag.style.position = "absolute";
              tag.style.inset = "0";
              tag.style.display = "grid";
              tag.style.placeItems = "center";
              tag.style.pointerEvents = "none";
              container.onclick = () => { tag.remove(); box.style.opacity = ""; };
              container.firstChild.prepend(tag);
            });
          }, 50);
        },
      },
      {
        name: "Start Heist",
        description: "Starts a heist against a player",
        inputs: [{
          name: "Player", type: "options",
          options: () => new Promise((res) => {
            const sn = stateNode();
            if (!sn || !sn.props.liveGameController._liveApp) return res([]);
            sn.props.liveGameController.getDatabaseVal("c", (d) => res(d ? Object.keys(d) : []));
          }),
        }],
        run: function (target) {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.getDatabaseVal("c", (all) => {
            const others = Object.entries(all || {})
              .filter(([name]) => name !== sn.props.client.name)
              .map(([name, d]) => ({ name, blook: d.b, doubloons: d.d || 0 }));
            if (!others.length) {
              sn.questionsToAnswer = 1;
              sn.randomQ();
              return;
            }
            const pick = others.find((o) => o.name === target) || others.sort((a, b) => b.doubloons - a.doubloons)[0];
            sn.setState({
              stage: "heist",
              heistInfo: { name: pick.name, blook: pick.blook },
              prizeAmount: Math.max(1000, pick.doubloons),
            });
          });
        },
      },
      {
        name: "Crash Host (Pirate)",
        description: "Sends the pirate-mode crash key",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/d/t",
            val: "t",
          });
        },
      },
    ],

    doom: [
      {
        name: "Fill Deck",
        description: "Fills the deck with maxed cards and artifacts. Map only.",
        run: function () {
          if (window.location.pathname !== "/tower/map") {
            return alertViaFrame("alert", "You need to be on the map to run this cheat!");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.props.tower.artifacts = ("Medical Kit|Fury Relic|Survival Guide|Steel Socks|Piggy Bank|" +
            "Lucky Feather|Coupon|Cheese|Tasty Egg|Training Weights|Mighty Shield|Toxic Waste|" +
            "Lifeline Totem|Cursed Hourglass|Band-Aid|Elder Coins|Captain's Anchor|Chess Pieces|" +
            "Pink Hippo|Anorak's Wizard Cap|Dave's Doggo|Anubis' Obelisk|Farm Tractor|Magic Seedling|" +
            "Just A Bone|Cozy Igloo|King's Crown|Sacred Scroll").split("|");
          sn.props.tower.cards = ("Chick,🌽|Chicken,🌽|Cow,🌽|Goat,🌽|Horse,🌽|Pig,🌽|Sheep,🌽|Duck,🌽|" +
            "Dog,🐾|Cat,🐾|Rabbit,🐾|Goldfish,🐾|Hamster,🐾|Turtle,🐾|Kitten,🐾|Puppy,🐾|" +
            "Bear,🌲|Moose,🌲|Fox,🌲|Raccoon,🌲|Squirrel,🌲|Owl,🌲|Hedgehog,🌲|" +
            "Baby Penguin,❄️|Penguin,❄️|Arctic Fox,❄️|Snowy Owl,❄️|Polar Bear,❄️|Arctic Hare,❄️|Seal,❄️|Walrus,❄️|" +
            "Tiger,🌴|Panther,🌴|Cockatoo,🌴|Orangutan,🌴|Anaconda,🌴|Macaw,🌴|Jaguar,🌴|Capuchin,🌴|Toucan,🌴|Parrot,🌴|" +
            "Elf,⚔️|Witch,⚔️|Wizard,⚔️|Fairy,⚔️|Slime Monster,⚔️|Jester,⚔️|Dragon,⚔️|Unicorn,⚔️|Queen,⚔️|King,⚔️|" +
            "Snow Globe,☃️|Holiday Gift,☃️|Hot Chocolate,☃️|Gingerbread Man,☃️|Gingerbread House,☃️|Holiday Wreath,☃️|" +
            "Snowman,☃️|Santa Claus,☃️|" +
            "Two of Spades,🏰|Eat Me,🏰|Drink Me,🏰|Alice,🏰|Queen of Hearts,🏰|Dormouse,🏰|White Rabbit,🏰|" +
            "Cheshire Cat,🏰|Caterpillar,🏰|Mad Hatter,🏰|King of Hearts,🏰")
            .split("|")
            .map((row) => {
              const [blook, cls] = row.split(",");
              return { strength: 20, charisma: 20, wisdom: 20, class: cls, blook };
            });
          try { sn.props.addTowerNode(); } catch (_) {}
          sn.setState({ showDeck: false });
        },
      },
      {
        name: "Max Cards",
        description: "Maxes every card already in the deck",
        run: function () {
          if (window.location.pathname !== "/tower/map") {
            return alertViaFrame("alert", "You need to be on the map to run this cheat!");
          }
          const sn = stateNode();
          if (!sn) return;
          sn.props.tower.cards.forEach((c) => {
            c.strength = 20;
            c.charisma = 20;
            c.wisdom = 20;
          });
        },
      },
      {
        name: "Max Health",
        description: "Fills your battle health",
        run: function () {
          if (window.location.pathname !== "/tower/battle") {
            return alertViaFrame("alert", "You need to be in battle to run this cheat!");
          }
          const sn = stateNode();
          if (sn) sn.setState({ myHealth: 100 });
        },
      },
      {
        name: "Max Card Stats",
        description: "Maxes your current card. Attribute screen only.",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          if (sn.state.phase !== "select") {
            return alertViaFrame("alert", "You must be on the attribute selection page!");
          }
          sn.setState({ myCard: { ...sn.state.myCard, strength: 20, charisma: 20, wisdom: 20 } });
        },
      },
      {
        name: "Min Enemy Stats",
        description: "Zeroes the enemy card. Attribute screen only.",
        run: function () {
          const sn = stateNode();
          if (!sn) return;
          if (sn.state.phase !== "select") {
            return alertViaFrame("alert", "You must be on the attribute selection page!");
          }
          sn.setState({ enemyCard: { ...sn.state.enemyCard, strength: 0, charisma: 0, wisdom: 0 } });
        },
      },
      {
        name: "Set Streak",
        description: "Sets your battle streak",
        inputs: [{ name: "Streak", type: "number", min: 0, value: 0 }],
        run: function (v) {
          if (window.location.pathname !== "/tower/battle") {
            return alertViaFrame("alert", "You need to be in battle to run this cheat!");
          }
          const sn = stateNode();
          if (sn) sn.setState({ myStreak: true, streak: v });
        },
      },
    ],
  });

  /* ---------------------------------------------------------------------
     11b. restored cheats
        the rebuild dropped a tail of the original tree. these are ported
        back with the same guards as the rest: every state read checked,
        every toggle with a real disable branch.
     --------------------------------------------------------------------- */
  const addCheats = (key, list) => {
    C[key] = (C[key] || []).concat(list);
  };

  const playerOptions = () =>
    new Promise((resolve) => {
      const sn = stateNode();
      if (!sn || !sn.props.liveGameController._liveApp) return resolve([]);
      sn.props.liveGameController.getDatabaseVal("c", (d) => resolve(d ? Object.keys(d) : []));
    });

  const firebaseDb = () => {
    const sn = stateNode();
    return sn?.props?.liveGameController?._liveApp?.database?.() || null;
  };

  /* shared: flood the host alert box through your tat slot */
  const floodAlertBox = (text) => {
    const sn = stateNode();
    if (!sn) return;
    if (!text) return log("No text entered. Operation cancelled.");
    const repeated = new Array(1700).fill(text).join(" ");
    sn.props.liveGameController.setVal({
      path: "c/" + sn.props.client.name + "/tat",
      val: "1,723,583,989,363" + repeated,
    });
  };

  /* shared: push ad text onto a target through your blook slot */
  const sendAdText = (player, text) => {
    const sn = stateNode();
    if (!sn) return;
    const blob = "Dog:" + new Array(500).fill(text).join(" ");
    sn.props.client.blook = blob;
    sn.props.liveGameController.setVal({ path: "c/" + sn.props.client.name + "/b", val: blob });
    sn.props.liveGameController.setVal({
      path: "c/" + sn.props.client.name + "/tat",
      val: String(player) + ":196",
    });
  };

  const adTextCheat = () => ({
    name: "Send Ad Text",
    description: "Sends a wall of text to another player. Overrides your blook.",
    inputs: [
      { name: "Player", type: "options", options: playerOptions },
      { name: "Text", type: "text" },
    ],
    run: function (player, text) {
      sendAdText(player, text);
    },
  });

  const floodCheat = () => ({
    name: "Flood Alert Box",
    description: "Fills the host alert box with repeated text",
    inputs: [{ name: "Text", type: "text" }],
    run: function (text) {
      floodAlertBox(text);
    },
  });

  /* ---- global ------------------------------------------------------- */
  addCheats("global", [
    {
      name: "Pin Guesser",
      description: "Brute forces live game pins and writes them to the title",
      run: function () {
        const title = document.querySelector("div[class*='titleText']");
        let guesses = 0;
        let burst = 0;
        const step = () => {
          const pin = Math.floor(9e6 * Math.random()) + 1e6;
          fetch("https://fb.blooket.com/c/firebase/id?id=" + pin, {
            method: "GET",
            credentials: "include",
          })
            .then((r) => r.json())
            .then((res) => {
              if (res && res.success === true) {
                log("Game found: " + pin);
                if (title) title.innerHTML = "Game Found!";
                const sn = stateNode();
                if (sn) sn.setState({ client: { ...sn.props.client, hostId: String(pin) } });
                return;
              }
              guesses++;
              if (title) title.innerHTML = "Guesses: " + guesses;
              burst++;
              if (burst > 15) {
                burst = 0;
                setTimeout(step, 1000);
              } else {
                step();
              }
            })
            .catch((err) => alertViaFrame("alert", "Error: " + err));
        };
        step();
      },
    },
    {
      name: "Set Blook Ad Text Ingame",
      description: "Puts a wall of blook text into your blook slot mid-game",
      inputs: [
        { name: "Blook", type: "options", options: BLOOK_NAMES },
        { name: "Repeats", type: "number", min: 1, value: 500 },
      ],
      run: function (blook, repeats) {
        const sn = stateNode();
        if (!sn) return;
        const blob = new Array(Math.max(1, repeats)).fill(blook).join(" ");
        sn.props.client.blook = blob;
        sn.props.liveGameController.setVal({ path: "c/" + sn.props.client.name + "/b", val: blob });
      },
    },
    floodCheat(),
    adTextCheat(),
    {
      name: "Sell Duplicate Blooks",
      description: "Sells every duplicate down to one. Blooks page only.",
      run: function () {
        if (!/dashboard.*\/blooks/.test(window.location.href)) {
          return alertViaFrame("alert", "This can only be ran in the Blooks page.");
        }
        if (!confirmViaFrame("Are you sure you want to sell your dupes? (Legendaries and rarer will not be sold)")) return;
        const sn = stateNode();
        if (!sn) return;
        (async () => {
          const started = Date.now();
          let out = "";
          for (const name in sn.state.blookData || {}) {
            const count = sn.state.blookData[name];
            if (count <= 1) continue;
            sn.setState({ blook: name, numToSell: count - 1 });
            const badge = document.querySelector("[class*='highlightedRarity']");
            const rarity = badge ? badge.innerText.trim() : "";
            if (["Legendary", "Chroma", "Mystical"].includes(rarity)) continue;
            out += "    " + name + " " + (count - 1);
            await sn.sellBlook({ preventDefault() {} }, true);
          }
          alertViaFrame("alert", "(" + (Date.now() - started) + "ms) Results: " + out.trim());
        })().catch(() => alertViaFrame("alert", "There was an error selling dupes."));
      },
    },
    {
      name: "Lobbychat",
      description: "Floating chat overlay with slash commands",
      run: function () {
        if (window.__eesaChatOverlay) {
          window.__eesaChatOverlay.remove();
          window.__eesaChatOverlay = null;
          return;
        }
        let seq = 0;
        const box = document.createElement("div");
        box.style.cssText =
          "position:fixed;bottom:20px;right:20px;width:300px;background:#fff;border:1px solid #ccc;" +
          "box-shadow:0 0 10px rgba(0,0,0,.2);font-family:Nunito,sans-serif;z-index:1000;word-wrap:break-word";

        const head = document.createElement("div");
        head.textContent = "Chat  (` to hide)";
        head.style.cssText = "padding:6px 10px;background:#f1f1f1;border-bottom:1px solid #ccc;font-weight:700;cursor:pointer";

        const body = document.createElement("div");
        body.style.cssText = "height:300px;overflow-y:auto;padding:10px;font-size:13px";

        const input = document.createElement("input");
        input.type = "text";
        input.placeholder = "Type a message...";
        input.style.cssText = "width:100%;box-sizing:border-box;padding:8px;border:none;border-top:1px solid #ccc;outline:0";

        box.append(head, body, input);
        document.body.appendChild(box);
        window.__eesaChatOverlay = box;

        const say = (text) => {
          const line = document.createElement("div");
          line.textContent = text;
          body.appendChild(line);
          body.scrollTop = body.scrollHeight;
        };

        const blooks = () => {
          const mod = Object.values(
            webpackJsonp.push([[ ], { 1234: (e, t, a) => { t.webpack = a; } }, [["1234"]]]).webpack.c
          ).find((m) => m.exports?.a?.Chick)?.exports?.a;
          return mod || {};
        };

        const send = (raw) => {
          const sn = stateNode();
          if (!sn || !sn.props.client.hostId) return say("You must be in a game to chat!");
          const controller = sn.props.liveGameController;

          if (raw.charAt(0) !== "/") {
            controller.setVal({
              id: sn.props.client.hostId,
              path: "c/" + sn.props.client.name + "/msg",
              val: { i: seq++, msg: raw },
            });
            return;
          }

          const parts = raw.split(" ");
          const cmd = parts.shift().replace("/", "");
          switch (cmd) {
            case "cb": {
              const wanted = parts.join(" ");
              const table = blooks();
              const hit = Object.keys(table).find((k) => k.toLowerCase() === wanted.toLowerCase());
              if (!hit) return say("No blook with that name was found!");
              say("Setting blook to " + hit + "!");
              controller.setVal({
                id: sn.props.client.hostId,
                path: "c/" + sn.props.client.name,
                val: { b: hit },
              });
              sn.props.client.blook = hit;
              break;
            }
            case "unlock": {
              const wanted = parts.join(" ");
              const table = blooks();
              const hit = Object.keys(table).find((k) => k.toLowerCase() === wanted.toLowerCase());
              if (!hit) return say("No blook with that name was found!");
              if (Array.isArray(sn.state.unlocks)) sn.state.unlocks.push(hit);
              sn.forceUpdate();
              say("Unlocked " + hit);
              break;
            }
            case "clear":
              body.innerHTML = "";
              break;
            case "list":
              controller.getDatabaseVal("c").then((d) => {
                const keys = Object.keys(d || {});
                say("Current Players(" + keys.length + "): " + keys.join(","));
              });
              break;
            case "dump":
              controller.getDatabaseVal("c/" + parts.join(" ")).then((d) => {
                say(d ? "Dump: " + JSON.stringify(d) : "Player not found!");
              });
              break;
            case "code":
              say("Game Code: " + sn.props.client.hostId);
              break;
            case "setval":
              controller.setVal({
                path: "c/" + sn.props.client.name + "/" + parts[0],
                val: parts.slice(1).join(" "),
              });
              break;
            case "setstate": {
              const patch = {};
              parts.forEach((pair) => {
                const [k, v] = pair.split(":");
                patch[k] = Number.isNaN(parseInt(v)) || String(parseInt(v)) !== v ? v : parseInt(v);
              });
              sn.setState(patch);
              say("Set Successful!");
              break;
            }
            case "tlog":
              window.logsv = !window.logsv;
              say("SetVal log set to " + (window.logsv ? "Enabled" : "Disabled"));
              break;
            case "ahelp":
              say("Advanced: setval, setstate, tlog, dumpstate");
              break;
            case "dumpstate": {
              const dump = Object.keys(sn.state).map((k) => {
                const v = sn.state[k];
                if (v == null) return k + ":N/A";
                return k + ":" + (Array.isArray(v) && typeof v === "object" ? "[Array]" : v);
              }).join("; ");
              say(dump);
              break;
            }
            case "help":
              say("Commands: help, ahelp, cb, unlock, list, dump, clear, code, setval, setstate, tlog, dumpstate");
              break;
            default:
              say("Unrecognized chat command!");
          }
        };

        const onKey = (ev) => {
          if (ev.key === "`") {
            box.style.display = box.style.display === "none" ? "block" : "none";
          }
        };
        document.addEventListener("keydown", onKey);

        input.addEventListener("keydown", (ev) => {
          if (ev.key !== "Enter") return;
          send(ev.target.value);
          ev.target.value = "";
        });
        head.addEventListener("click", () => {
          body.style.display = body.style.display === "none" ? "block" : "none";
        });

        try {
          const repo = firebaseDb()?._delegate?._repoInternal?.server_;
          if (repo && !window.__eesaChatHook) {
            const original = repo.onDataUpdate_;
            repo.onDataUpdate_ = function (path, val, a, b) {
              if (val && String(path).includes("/msg") && val.msg) {
                say(String(path).split("/")[2] + ": " + val.msg);
              }
              return original.call(this, path, val, a, b);
            };
            window.__eesaChatHook = true;
            say("Lobbychat successfully loaded!");
          } else if (repo) {
            say("Lobbychat already hooked.");
          } else {
            say("Make sure you're in a game!");
          }
        } catch (err) {
          say("Chat hook failed: " + err.message);
        }
      },
    },
  ]);

  /* ---- host --------------------------------------------------------- */
  addCheats("host", [
    {
      name: "Toggle Spooky Theme",
      description: "Flips the spooky season flag on the host screen",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        sn.season = sn.season ? 0 : 1;
        sn.render();
      },
    },
    {
      name: "Render Hours on Host Timer",
      description: "Forces the host timer to render HH:mm:ss",
      run: function () {
        const reg = "/(\\[[^\\[]*\\])|(\\\\)?(LTS|LT|LL?L?L?|l{1,4})/g";
        if (!window.__eesaHoursPatched) {
          const origTest = RegExp.prototype.test;
          RegExp.prototype.test = function (a) {
            if (a === "mm:ss" && String(this) === reg) return true;
            return origTest.apply(this, arguments);
          };
          const origReplace = String.prototype.replace;
          String.prototype.replace = function (a, b) {
            if (String(this) === "mm:ss" && String(a) === reg) return "HH:mm:ss";
            return origReplace.apply(this, arguments);
          };
          window.__eesaHoursPatched = true;
        }
      },
    },
    {
      name: "View Lobbychat Logs",
      description: "Floating box of every message players send. Right Shift toggles.",
      run: function () {
        if (window.__eesaLogBox) {
          window.__eesaLogBox.remove();
          window.__eesaLogBox = null;
          return;
        }
        const box = document.createElement("div");
        box.style.cssText =
          "position:fixed;bottom:20px;right:340px;width:300px;height:400px;background:#fff;" +
          "border:1px solid #ccc;box-shadow:0 0 10px rgba(0,0,0,.2);z-index:1000;word-wrap:break-word;display:block";

        const head = document.createElement("div");
        head.textContent = "Chat Logs (RSHIFT to hide)";
        head.style.cssText = "padding:6px 10px;background:#f1f1f1;border-bottom:1px solid #ccc;font-weight:700";

        const body = document.createElement("div");
        body.style.cssText = "height:360px;overflow-y:auto;padding:10px;font-size:13px";

        box.append(head, body);
        document.body.appendChild(box);
        window.__eesaLogBox = box;

        const say = (text) => {
          const line = document.createElement("div");
          line.textContent = text;
          body.appendChild(line);
          body.scrollTop = body.scrollHeight;
        };

        const onKey = (ev) => {
          if (ev.key === "Shift" && ev.code === "ShiftRight") {
            box.style.display = box.style.display === "none" ? "block" : "none";
          }
        };
        document.addEventListener("keydown", onKey);

        try {
          const repo = firebaseDb()?._delegate?._repoInternal?.server_;
          if (!repo) return say("Make sure you're in a game!");
          const original = repo.onDataUpdate_;
          repo.onDataUpdate_ = function (path, val, a, b) {
            if (val && String(path).includes("/msg") && val.msg) {
              say(String(path).split("/")[2] + ": " + val.msg);
            }
            return original.call(this, path, val, a, b);
          };
          say("Chat logs loaded!");
        } catch (err) {
          say("Hook failed: " + err.message);
        }
      },
    },
    {
      name: "Anti-Flood",
      description: "Blocks clients whose names look like flood bots",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          if (this.data && this.data.ref) this.data.ref.off();
          if (this.data && this.data.timer) clearInterval(this.data.timer);
          this.data = null;
          return;
        }
        const sn = stateNode();
        if (!sn) return;
        this.enabled = true;
        this.data = { ref: null, timer: null };
        const seen = {};
        const counts = {};

        sn.props.liveGameController
          .getDatabaseRef("c")
          .then((ref) => {
            if (!this.enabled) return;
            this.data.ref = ref;
            ref.on("value", (snap) => {
              const clients = snap.val() || {};
              const fresh = [];
              for (const name in clients) {
                if (!seen[name]) {
                  fresh.push(name);
                  const stem = name.replace(/[0-9]/g, "");
                  counts[stem] = (counts[stem] || 0) + 1;
                }
              }
              for (const name in clients) seen[name] = true;
              for (const name of fresh) {
                const stem = name.replace(/[0-9]/g, "");
                if (clients[name].g || counts[stem] > 1) {
                  sn.props.liveGameController.blockUser(name);
                  counts[stem]--;
                  log("Blocked flooder: " + name);
                }
              }
            });
          })
          .catch((err) => {
            log("Anti-Flood failed: " + err.message);
            this.enabled = false;
            this.data = null;
          });
      },
    },
  ]);

  /* ---- gold --------------------------------------------------------- */
  addCheats("gold", [
    floodCheat(),
    adTextCheat(),
    {
      name: "Remove Lose 25%-50%",
      description: "Hides the lose-a-percentage chests",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          document.querySelectorAll(".eesa-esp").forEach((n) => n.remove());
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          document.querySelectorAll('div[role="button"]').forEach((btn) => {
            const label = btn.innerText;
            if (label === "Lose 25%" || label === "Lose 50%") btn.style.display = "none";
          });
          const sn = stateNode();
          if (!sn || sn.state.stage !== "prize") return;
          const body = document.querySelector("div[class*='regularBody']")?.children?.[1];
          if (!body) return;
          (sn.state.choices || []).forEach((choice, i) => {
            const cell = body.children[i];
            if (!cell) return;
            cell.querySelector(".eesa-esp")?.remove();
            const tag = document.createElement("p");
            tag.className = "eesa-esp";
            tag.innerText = choice.text;
            tag.style.cssText =
              "text-align:center;font-size:30px;color:white;font-family:'Titan One',sans-serif;" +
              "border-color:black;margin-top:200px;opacity:0";
            cell.appendChild(tag);
          });
        }, 50);
      },
    },
    {
      name: "Reset Players Gold",
      description: "Sets a chosen player's gold to 0",
      inputs: [{ name: "Player", type: "options", options: playerOptions }],
      run: function (player) {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.setVal({
          path: "c/" + sn.props.client.name,
          val: { b: sn.props.client.blook, g: sn.state.gold, tat: String(player) + ":swap:0" },
        });
      },
    },
    {
      name: "Reset All Players' Gold",
      description: "Walks every client and zeroes their gold",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.getDatabaseVal("c", async (all) => {
          if (!all) return;
          let count = 0;
          for (const name of Object.keys(all)) {
            if (name === sn.props.client.name) continue;
            sn.props.liveGameController.setVal({
              path: "c/" + sn.props.client.name,
              val: { b: sn.props.client.blook, g: sn.state.gold, tat: name + ":swap:0" },
            });
            count++;
            await new Promise((r) => setTimeout(r, 4000));
          }
          alertViaFrame("alert", "Reset " + count + " players' gold!");
        });
      },
    },
  ]);

  /* ---- crypto ------------------------------------------------------- */
  addCheats("crypto", [
    floodCheat(),
    adTextCheat(),
    {
      name: "Always Triple",
      description: "Forces every choice to triple crypto",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({
            choices: [{ type: "mult", val: 3, rate: 0.075, blook: "Brainy Bot", text: "Triple Crypto" }],
          });
        }, 50);
      },
    },
    {
      name: "Always Quintuple",
      description: "Forces every choice to quintuple crypto",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({
            choices: [{ type: "mult", val: 5, rate: 0.075, blook: "Ice Elemental", text: "Quintuple Crypto" }],
          });
        }, 50);
      },
    },
    {
      name: "Always Hack",
      description: "Forces every choice to a hack",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          const sn = stateNode();
          if (!sn) return;
          sn.setState({
            choices: [{ type: "hack", val: 3, rate: 0.075, blook: "Mega Bot", text: "HACK" }],
          });
        }, 50);
      },
    },
    {
      name: "Crash Password",
      description: "Overwrites your password field with a crash value",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/p",
            val: sn.state?.password,
          });
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name + "/p/toString",
            val: "crash",
          });
        }, 25);
      },
    },
    {
      name: "Set Freeze Password",
      description: "Sends a multi-megabyte password that stalls attackers",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        const chars = ["\u2f9f", "\u4fff", "\u4f52", "\u0E47", "\u4FF1", "\u4FF2"];
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          sn.setState({ password: "" });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, p: "", cr: sn.state.crypto },
          });
          return;
        }
        this.enabled = true;
        this.data = setInterval(() => {
          const blob = new Array(3e6)
            .fill(0)
            .map(() => chars[Math.floor(Math.random() * chars.length)])
            .join("");
          sn.setState({ password: blob });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, p: blob, cr: sn.state.crypto },
          });
        }, 25);
      },
    },
    {
      name: "Remove Hack",
      description: "Clears an incoming hack on your screen",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        sn.setState({ hack: "" });
      },
    },
  ]);

  /* ---- voyage ------------------------------------------------------- */
  addCheats("voyage", [
    floodCheat(),
    adTextCheat(),
    {
      name: "Swap Doubloons",
      description: "Swaps your doubloons with another player",
      inputs: [{ name: "Player", type: "options", options: playerOptions }],
      run: function (player) {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.getDatabaseVal("c", (all) => {
          const others = Object.entries(all || {})
            .sort((a, b) => (b[1].d || 0) - (a[1].d || 0))
            .filter(([name]) => name !== sn.props.client.name);
          if (!others.length) return;
          const pick = others.find(([name]) => name === player) || others[0];
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: {
              b: sn.props.client.blook,
              d: pick[1].d,
              tat: pick[0] + ":" + ((pick[1].d || 0) - sn.state.doubloons),
            },
          });
          sn.setState({ doubloons: pick[1].d });
        });
      },
    },
    {
      name: "Take Doubloons",
      description: "Adds another player's doubloons to yours",
      inputs: [{ name: "Player", type: "options", options: playerOptions }],
      run: function (player) {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.getDatabaseVal("c", (all) => {
          const others = Object.entries(all || {})
            .sort((a, b) => (b[1].d || 0) - (a[1].d || 0))
            .filter(([name]) => name !== sn.props.client.name);
          if (!others.length) return;
          const pick = others.find(([name]) => name === player) || others[0];
          const theirs = pick[1].d || 0;
          sn.setState({ doubloons: sn.state.doubloons + theirs });
          sn.props.liveGameController.setVal({
            path: "c/" + sn.props.client.name,
            val: { b: sn.props.client.blook, d: theirs, tat: pick[0] + ":" + theirs },
          });
        });
      },
    },
  ]);

  /* ---- cafe --------------------------------------------------------- */
  addCheats("cafe", [
    {
      name: "Attack Player",
      description: "Sends a health inspection to a named player",
      inputs: [{ name: "Player's Name", type: "text" }],
      run: function (player) {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.setVal({
          path: "c/" + sn.props.client.name + "/tat",
          val: String(player) + ":inspect",
        });
      },
    },
    {
      name: "Spam Attack Player",
      description: "Repeats the inspection every 50ms",
      type: "toggle",
      enabled: false,
      data: null,
      inputs: [{ name: "Player's Name", type: "text" }],
      run: function (player) {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          return;
        }
        const sn = stateNode();
        if (!sn) return;
        this.enabled = true;
        const action = String(player) + ":inspect";
        this.data = setInterval(() => {
          sn.props.liveGameController.setVal({
            id: sn.props.client.hostId,
            path: "c/" + sn.props.client.name + "/tat",
            val: action,
          });
        }, 50);
      },
    },
  ]);

  /* ---- defense ------------------------------------------------------ */
  addCheats("defense", [
    {
      name: "Earthquake",
      description: "Shuffles every placed tower around the map",
      run: function () {
        const sn = stateNode();
        if (!sn || !sn.tiles || !sn.towers) return;
        sn.setState(
          {
            eventName: "Earthquake",
            event: {
              short: "e",
              color: "#805500",
              icon: "fas fa-mountain",
              desc: "All of your towers get mixed up",
              rate: 0.02,
            },
            buyTowerName: "",
            buyTower: {},
          },
          () => {
            sn.eventTimeout = setTimeout(() => sn.setState({ event: {}, eventName: "" }), 6000);
          }
        );
        sn.tiles.forEach((row) => row.forEach((cell, x) => { if (cell === 3) row[x] = 0; }));
        const free = sn.tiles
          .flatMap((row, y) => row.map((cell, x) => (cell === 0 ? { x, y } : null)))
          .filter(Boolean)
          .sort(() => 0.5 - Math.random());
        sn.towers.forEach((tower) => {
          const spot = free.shift();
          if (!spot) return;
          tower.move(spot.x, spot.y, sn.tileSize);
          sn.tiles[spot.y][spot.x] = 3;
        });
      },
    },
    {
      name: "Place Blooks Anywhere",
      description: "Clears every tile so towers fit anywhere",
      run: function () {
        const sn = stateNode();
        if (!sn || !sn.tiles) return;
        for (let i = 0; i < sn.tiles.length; i++) sn.tiles[i] = Array(sn.tiles[i].length).fill(0);
      },
    },
  ]);

  /* ---- defense2 ----------------------------------------------------- */
  addCheats("defense2", [
    {
      name: "Crash Host (Defense 2)",
      description: "Sends the defense2 crash key. May need a few tries.",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.setVal({
          path: "c/" + sn.props.client.name + "/d/t",
          val: "t",
        });
      },
    },
  ]);

  /* ---- fishing ------------------------------------------------------ */
  const FISH_TABLE = {
    "Old Boot": { rarity: "Trash", min: 1, max: 10, tiers: ["F", "D", "C"] },
    Waffle: { rarity: "Trash", min: 1, max: 10, tiers: ["F", "D", "C"] },
    "Two of Spades": { rarity: "Trash", min: 1, max: 10, tiers: ["F", "D", "C"] },
    Jellyfish: { rarity: "Easy One", min: 10, max: 25, tiers: ["D", "C", "B"] },
    Clownfish: { rarity: "Easy One", min: 20, max: 45, tiers: ["D", "C", "B"] },
    Goldfish: { rarity: "Easy One", min: 30, max: 65, tiers: ["D", "C", "B"] },
    Frog: { rarity: "Easy One", min: 50, max: 100, tiers: ["D", "C", "B"] },
    "Blizzard Clownfish": { rarity: "Great Catch", min: 75, max: 125, tiers: ["D", "C", "B"] },
    Turtle: { rarity: "Great Catch", min: 100, max: 150, tiers: ["D", "C", "B", "A"] },
    Cat: { rarity: "Great Catch", min: 100, max: 200, tiers: ["D", "C", "B", "A"] },
    "Lovely Frog": { rarity: "Great Catch", min: 150, max: 350, tiers: ["D", "C", "B", "A"] },
    "Lucky Frog": { rarity: "Great Catch", min: 200, max: 400, tiers: ["D", "C", "B", "A"] },
    "Poison Dart Frog": { rarity: "Great Catch", min: 250, max: 750, tiers: ["D", "C", "B", "A"] },
    Seal: { rarity: "Rare Find", min: 500, max: 1000, tiers: ["D", "C", "B", "A"] },
    Walrus: { rarity: "Rare Find", min: 700, max: 2200, tiers: ["D", "C", "B", "A"] },
    Fairy: { rarity: "Rare Find", min: 1500, max: 2500, tiers: ["D", "C", "B", "A"] },
    Crab: { rarity: "Rare Find", min: 1000, max: 3000, tiers: ["D", "C", "B", "A"] },
    "Lemon Crab": { rarity: "Rare Find", min: 2000, max: 5000, tiers: ["C", "B", "A"] },
    Pufferfish: { rarity: "Rare Find", min: 2000, max: 4000, tiers: ["D", "C", "B", "A"] },
    Blobfish: { rarity: "Rare Find", min: 3000, max: 5000, tiers: ["D", "C", "B", "A"] },
    "Rainbow Jellyfish": { rarity: "Epic Grab", min: 7000, max: 10000, tiers: ["C", "B", "A"] },
    Octopus: { rarity: "Epic Grab", min: 10000, max: 15000, tiers: ["C", "B", "A"] },
    "Pirate Pufferfish": { rarity: "Epic Grab", min: 12000, max: 20000, tiers: ["C", "B", "A"] },
    "Donut Blobfish": { rarity: "Epic Grab", min: 13000, max: 25000, tiers: ["C", "B", "A"] },
    "Crimson Octopus": { rarity: "Epic Grab", min: 15000, max: 30000, tiers: ["B", "A"] },
    Narwhal: { rarity: "Catch of the Day", min: 25000, max: 50000, tiers: ["B", "A", "S"] },
    "Baby Shark": { rarity: "Catch of the Day", min: 50000, max: 100000, tiers: ["B", "A", "S"] },
    Megalodon: { rarity: "Catch of the Day", min: 250000, max: 500000, tiers: ["B", "A", "S"] },
    Alien: { rarity: "Angler's Legend", min: 500000, max: 700000, tiers: ["A", "S"] },
    "Rainbow Narwhal": { rarity: "Angler's Legend", min: 750000, max: 1000000, tiers: ["A", "S", "S+"] },
    UFO: { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    "Santa Claus": { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    "Swamp Monster": { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    "Red Astronaut": { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    "Spooky Pumpkin": { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    Dragon: { rarity: "Angler's Legend", min: 1000000, max: 2000000, tiers: ["A", "S", "S+"] },
    "Tim the Alien": { rarity: "Angler's Legend", min: 1500000, max: 2500000, tiers: ["A", "S", "S+"] },
  };
  const FISH_SPECIAL = ["Crab", "Jellyfish", "Frog", "Pufferfish", "Octopus", "Narwhal", "Megalodon", "Blobfish", "Baby Shark"];

  addCheats("fishing", [
    {
      name: "Frenzy",
      description: "Sets everyone into frenzy once",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        sn.props.liveGameController.setVal({
          path: "c/" + sn.props.client.name,
          val: { b: sn.props.client.blook, w: sn.state.weight, f: "Frenzy", s: true },
        });
      },
    },
    {
      name: "Set Next Fish",
      description: "Forces the next catch to a chosen fish",
      inputs: [{ name: "Fish", type: "options", options: Object.keys(FISH_TABLE) }],
      run: function (fish) {
        const sn = stateNode();
        if (!sn) return;
        if (!FISH_TABLE[fish]) return alertViaFrame("alert", "That fish does not exist!");
        if (!window.__eesaFishHook) {
          const original = sn.answerNext;
          sn.answerNext = function () {
            const live = stateNode();
            if (live && live.state.hackFish) {
              const pick = FISH_TABLE[live.state.hackFish];
              if (!pick) return original.apply(this, arguments);
              const weight = Math.floor(Math.random() * (pick.max - pick.min) + pick.min);
              live.setState({
                stage: "caught",
                isCast: false,
                fish: {
                  name: live.state.hackFish,
                  rarity: pick.rarity,
                  weight,
                  tier: pick.tiers[Math.floor(Math.random() * pick.tiers.length)],
                  isSpecial: FISH_SPECIAL.includes(live.state.hackFish) && Math.floor(100 * Math.random()) < 8,
                },
                claimReady: false,
              });
              setTimeout(() => {
                const again = stateNode();
                if (again) again.setState({ claimReady: true });
              }, 1600);
              live.state.hackFish = null;
              return;
            }
            return original.apply(this, arguments);
          };
          window.__eesaFishHook = true;
        }
        sn.state.hackFish = fish;
      },
    },
  ]);

  /* ---- flappy ------------------------------------------------------- */
  addCheats("flappy", [
    {
      name: "Change Game Code",
      description: "Replaces the game canvas with your own HTML",
      inputs: [{ name: "HTML Code", type: "text" }],
      run: function (html) {
        if (!html) return;
        const canvas = document.querySelector('canvas[width="320"][height="480"]');
        if (!canvas) return;
        const wrapper = document.createElement("div");
        wrapper.style.width = "320px";
        wrapper.style.height = "480px";
        wrapper.style.overflow = "auto";
        wrapper.style.boxSizing = "border-box";
        wrapper.style.position = canvas.style.position;
        wrapper.style.marginLeft = canvas.style.marginLeft;
        wrapper.style.marginTop = canvas.style.marginTop;
        wrapper.style.cursor = canvas.style.cursor;
        wrapper.style.backgroundColor = "#f0f0f0";
        wrapper.innerHTML = html;
        canvas.parentNode.replaceChild(wrapper, canvas);
        document.querySelector("div._scoreText_e2c5l_7")?.remove();
      },
    },
  ]);

  /* ---- doom --------------------------------------------------------- */
  addCheats("doom", [
    {
      name: "Set Coins",
      description: "Sets your tower coins. Battle only.",
      inputs: [{ name: "Coins", type: "number", min: 0, value: 0 }],
      run: function (coins) {
        if (window.location.pathname !== "/tower/battle") {
          return alertViaFrame("alert", "You need to be in battle to run this cheat!");
        }
        const sn = stateNode();
        if (!sn) return;
        try {
          sn.props.setTowerCoins(coins);
        } catch (_) {
          sn.setState({ myCoins: coins });
        }
      },
    },
  ]);

  /* ---- brawl -------------------------------------------------------- */
  const brawlScene = () => {
    const sn = stateNode();
    return sn?.game?.current?.scene?.scenes?.[0] || null;
  };
  const enemyColliders = () =>
    brawlScene()
      ?.physics.world.colliders._active.filter((c) =>
        c.callbackContext?.toString().includes("invulnerableTime")
      ) || [];

  addCheats("brawl", [
    {
      name: "Double Enemy XP",
      description: "Doubles every enemy's xp drop",
      run: function () {
        for (const collider of enemyColliders()) {
          const group = collider.object2;
          if (!group || !group.classType) continue;
          const proto = group.classType.prototype;
          if (!proto.__eesaXp) {
            const original = proto.start;
            proto.start = function () {
              original.apply(this, arguments);
              this.val *= 2;
            };
            proto.__eesaXp = true;
          }
          (group.children?.entries || []).forEach((e) => { e.val *= 2; });
        }
      },
    },
    {
      name: "Half Enemy Speed",
      description: "Halves every enemy's movement speed",
      run: function () {
        for (const collider of enemyColliders()) {
          const group = collider.object2;
          if (!group || !group.classType) continue;
          const proto = group.classType.prototype;
          if (!proto.__eesaSpeed) {
            const original = proto.start;
            proto.start = function () {
              original.apply(this, arguments);
              this.speed *= 0.5;
            };
            proto.__eesaSpeed = true;
          }
          (group.children?.entries || []).forEach((e) => { e.speed *= 0.5; });
        }
      },
    },
    {
      name: "Instant Kill",
      description: "Sets every enemy's hp to 1",
      run: function () {
        for (const collider of enemyColliders()) {
          const group = collider.object2;
          if (!group || !group.classType) continue;
          const proto = group.classType.prototype;
          if (!proto.__eesaHp) {
            const original = proto.start;
            proto.start = function () {
              original.apply(this, arguments);
              this.hp = 1;
            };
            proto.__eesaHp = true;
          }
          (group.children?.entries || []).forEach((e) => { e.hp = 1; });
        }
      },
    },
    {
      name: "Magnet",
      description: "Pulls all xp on screen to you",
      run: function () {
        const collider = brawlScene()?.physics.world.colliders._active.find((c) =>
          c.collideCallback?.toString().includes("magnetTime")
        );
        if (!collider) return;
        collider.collideCallback(
          { active: true },
          { active: true, setActive() {}, setVisible() {} }
        );
      },
    },
    {
      name: "Max Current Abilities",
      description: "Levels every ability to 10",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        const scene = brawlScene();
        if (!scene) return;
        for (const [name, level] of Object.entries(sn.state.abilities || {})) {
          for (let i = 0; i < 10 - level; i++) {
            scene.game.events.emit("level up", name, sn.state.abilities[name]++);
          }
        }
        const steps = [1, 3, 5, 10, 15, 25, 35];
        const nearest = steps.sort((a, b) => Math.abs(a - sn.state.level) - Math.abs(b - sn.state.level))[0];
        sn.setState({ level: (scene.level = nearest - 1) });
      },
    },
    {
      name: "Next Level",
      description: "Skips you to the next level threshold",
      run: function () {
        const sn = stateNode();
        if (!sn) return;
        const scene = brawlScene();
        if (!scene) return;
        const pair = scene.physics.world.colliders._active.find((c) =>
          c.collideCallback?.toString().includes('emit("xp"')
        );
        if (!pair) return;
        const { object1: source, object2: group } = pair;
        const level = sn.state.level;
        const target =
          level === 1 ? 1 : level < 5 ? 5 : level < 10 ? 10 : level < 20 ? 20 :
          level < 30 ? 30 : level < 40 ? 40 : level < 50 ? 50 : 100;
        group.get().spawn(source.x, source.y, target - sn.xp);
      },
    },
    {
      name: "Set Level",
      description: "Sets your brawl level",
      inputs: [{ name: "Level", type: "number", min: 1, value: 1 }],
      run: function (level) {
        const sn = stateNode();
        if (sn) sn.setState({ level });
      },
    },
  ]);

  /* ---- kingdom ------------------------------------------------------ */
  addCheats("kingdom", [
    {
      name: "Choice ESP",
      description: "Shows the yes/no stat deltas on a guest",
      type: "toggle",
      enabled: false,
      data: null,
      run: function () {
        if (this.enabled) {
          this.enabled = false;
          clearInterval(this.data);
          this.data = null;
          document.querySelectorAll(".choiceESP").forEach((n) => n.remove());
          return;
        }
        this.enabled = true;
        const stats = ["materials", "people", "happiness", "gold"];
        this.data = setInterval(() => {
          const sn = stateNode();
          if (!sn || sn.state.phase !== "choice" || !sn.state.guest) return;
          const cells = Array.prototype.reduce.call(
            document.querySelectorAll("[class*=statContainer]"),
            (acc, node, i) => {
              if (stats[i]) acc[stats[i]] = node;
              return acc;
            },
            {}
          );
          document.querySelectorAll(".choiceESP").forEach((n) => n.remove());
          const paint = (source, color) => {
            Object.keys(source || {}).forEach((key) => {
              const cell = cells[key];
              if (!cell) return;
              const tag = document.createElement("div");
              tag.className = "choiceESP";
              tag.style = "font-size:24px;font-weight:bolder;color:" + color;
              tag.innerText = String(source[key]);
              cell.appendChild(tag);
            });
          };
          paint(sn.state.guest.yes, "rgb(75, 194, 46)");
          paint(sn.state.guest.no, "darkred");
          document.querySelectorAll("[class*=guestButton][role=button]").forEach((btn) => {
            btn.onclick = () => document.querySelectorAll(".choiceESP").forEach((n) => n.remove());
          });
        }, 50);
      },
    },
  ]);

  /* ---- rush --------------------------------------------------------- */
  addCheats("rush", [
    {
      name: "Freeze Host",
      description: "Sends an absurd blook count. May be permanent.",
      run: function () {
        const big =
          "99999999999999999999999999999999999999999999999999999999999999999999999999999999" +
          "99999999999999999999999999999999999999999999999999999999999999999999999999999999" +
          "99999999999999999999999999999999999999999999999999999999999999999999999999999999";
        const sn = stateNode();
        if (!sn) return;
        sn.setState({ numBlooks: big });
        sn.props.liveGameController.setVal({
          path: (sn.isTeam ? "a/" : "c/") + sn.props.client.name + "/bs",
          val: big,
        });
      },
    },
  ]);

  /* ---------------------------------------------------------------------
     11a. theme presets
        every preset carries all nine css vars. a partial preset would
        leave the previous scheme bleeding through the missing slots.
     --------------------------------------------------------------------- */
  const THEME_PRESETS = {
    Default: {
      backgroundColor: "rgb(11, 194, 207)", infoColor: "#9a49aa", cheatList: "#9a49aa",
      defaultButton: "#9a49aa", enabledButton: "#47A547", disabledButton: "#A02626",
      textColor: "white", inputColor: "#7a039d", contentBackground: "rgb(64, 17, 95)",
    },
    Landscapes: {
      backgroundColor: "rgb(64, 116, 62)", infoColor: "#2f5d33", cheatList: "#2f5d33",
      defaultButton: "#4c8a4f", enabledButton: "#2e7d32", disabledButton: "#8b3a2f",
      textColor: "white", inputColor: "#3f6b41", contentBackground: "rgb(28, 52, 28)",
    },
    Blacket: {
      backgroundColor: "#0f0f0f", infoColor: "#1b1b1b", cheatList: "#1b1b1b",
      defaultButton: "#2a2a2a", enabledButton: "#1f4a24", disabledButton: "#4a1f1f",
      textColor: "#e8e8e8", inputColor: "#151515", contentBackground: "#000000",
    },
    Ploopit: {
      backgroundColor: "rgb(255, 128, 191)", infoColor: "#c2185b", cheatList: "#c2185b",
      defaultButton: "#e91e63", enabledButton: "#2e9e4f", disabledButton: "#8e2b2b",
      textColor: "white", inputColor: "#ad1457", contentBackground: "rgb(120, 15, 60)",
    },
    Betastar: {
      backgroundColor: "rgb(20, 110, 220)", infoColor: "#0d3f7a", cheatList: "#0d3f7a",
      defaultButton: "#1565c0", enabledButton: "#2e7d32", disabledButton: "#8c2f2f",
      textColor: "white", inputColor: "#0b2f5c", contentBackground: "rgb(8, 28, 58)",
    },
    "Skool.lol": {
      backgroundColor: "rgb(247, 208, 44)", infoColor: "#b58900", cheatList: "#b58900",
      defaultButton: "#e0a800", enabledButton: "#2e7d32", disabledButton: "#8a3b12",
      textColor: "#111", inputColor: "#c79a00", contentBackground: "rgb(230, 190, 40)",
    },
    "Blue-Purple": {
      backgroundColor: "rgb(72, 61, 139)", infoColor: "#4b3f8c", cheatList: "#4b3f8c",
      defaultButton: "#5e4fbf", enabledButton: "#2f8f4e", disabledButton: "#8a2b3a",
      textColor: "white", inputColor: "#3b3172", contentBackground: "rgb(38, 30, 74)",
    },
    "Saint Patricks": {
      backgroundColor: "rgb(0, 128, 0)", infoColor: "#056b2b", cheatList: "#056b2b",
      defaultButton: "#0a8f3a", enabledButton: "#1f9d4d", disabledButton: "#8a3b12",
      textColor: "white", inputColor: "#04562a", contentBackground: "rgb(3, 48, 24)",
    },
    Halloween: {
      backgroundColor: "rgb(30, 15, 5)", infoColor: "#c25a00", cheatList: "#c25a00",
      defaultButton: "#ef6c00", enabledButton: "#4caf50", disabledButton: "#7a1f1f",
      textColor: "#ffe0b2", inputColor: "#8a3d00", contentBackground: "rgb(18, 9, 3)",
    },
    Fall: {
      backgroundColor: "rgb(120, 63, 22)", infoColor: "#6d3510", cheatList: "#6d3510",
      defaultButton: "#a0522d", enabledButton: "#558b2f", disabledButton: "#7a1f1f",
      textColor: "#ffe8cc", inputColor: "#5a2c0d", contentBackground: "rgb(52, 26, 10)",
    },
    Winter: {
      backgroundColor: "rgb(200, 235, 255)", infoColor: "#4a7fa5", cheatList: "#4a7fa5",
      defaultButton: "#6fa8d0", enabledButton: "#3f8f6a", disabledButton: "#a04a4a",
      textColor: "#0b2b40", inputColor: "#8ec4e6", contentBackground: "rgb(150, 200, 230)",
    },
    "Crypto Hack": {
      backgroundColor: "rgb(40, 10, 70)", infoColor: "#5b0fa8", cheatList: "#5b0fa8",
      defaultButton: "#7b1fd1", enabledButton: "#00a86b", disabledButton: "#8a1f3a",
      textColor: "#c9f7ff", inputColor: "#3d0a6e", contentBackground: "rgb(20, 5, 38)",
    },
    "Fishing Frenzy": {
      backgroundColor: "rgb(6, 60, 110)", infoColor: "#08406f", cheatList: "#08406f",
      defaultButton: "#0b6fa8", enabledButton: "#1f8f5f", disabledButton: "#7a2b2b",
      textColor: "#d8f2ff", inputColor: "#053457", contentBackground: "rgb(3, 30, 56)",
    },
    "Deceptive Dinos": {
      backgroundColor: "rgb(30, 70, 30)", infoColor: "#1f4d1f", cheatList: "#1f4d1f",
      defaultButton: "#2e7d32", enabledButton: "#43a047", disabledButton: "#7a2b1f",
      textColor: "#e8f5e9", inputColor: "#173d17", contentBackground: "rgb(12, 34, 12)",
    },
    "Blook Rush": {
      backgroundColor: "rgb(140, 20, 20)", infoColor: "#7a1010", cheatList: "#7a1010",
      defaultButton: "#c62828", enabledButton: "#2e7d32", disabledButton: "#5c1a1a",
      textColor: "white", inputColor: "#5e0d0d", contentBackground: "rgb(48, 8, 8)",
    },
    Factory: {
      backgroundColor: "rgb(70, 75, 85)", infoColor: "#3c4149", cheatList: "#3c4149",
      defaultButton: "#546070", enabledButton: "#3f7f4f", disabledButton: "#7a3b3b",
      textColor: "white", inputColor: "#2e343c", contentBackground: "rgb(28, 32, 38)",
    },
    Cafe: {
      backgroundColor: "rgb(150, 95, 55)", infoColor: "#7a4a22", cheatList: "#7a4a22",
      defaultButton: "#a3672f", enabledButton: "#4f8a3f", disabledButton: "#7a2b1f",
      textColor: "#fff3e0", inputColor: "#5e3717", contentBackground: "rgb(48, 28, 12)",
    },
    "Tower of Doom": {
      backgroundColor: "rgb(35, 15, 25)", infoColor: "#5c1a2e", cheatList: "#5c1a2e",
      defaultButton: "#8b1e3f", enabledButton: "#2e7d32", disabledButton: "#5c1010",
      textColor: "#ffd9d9", inputColor: "#431024", contentBackground: "rgb(18, 7, 12)",
    },
    "Monster Brawl": {
      backgroundColor: "rgb(20, 45, 20)", infoColor: "#2e6b2e", cheatList: "#2e6b2e",
      defaultButton: "#4caf50", enabledButton: "#8bc34a", disabledButton: "#7a2b1f",
      textColor: "#e8ffe8", inputColor: "#173317", contentBackground: "rgb(10, 26, 10)",
    },
    "Tower Defense 2": {
      backgroundColor: "rgb(12, 24, 60)", infoColor: "#1a2f6b", cheatList: "#1a2f6b",
      defaultButton: "#2a4bb0", enabledButton: "#2e7d32", disabledButton: "#7a2b2b",
      textColor: "#dbe6ff", inputColor: "#101f45", contentBackground: "rgb(6, 12, 32)",
    },
  };

  const applyTheme = (palette, name) => {
    store.setItem("theme", Object.assign({}, palette));
    if (name) store.setItem("themeName", name);
    const sheet = cssVars.sheet;
    if (!sheet || !sheet.cssRules[0]) return;
    for (const key in palette) sheet.cssRules[0].style.setProperty("--" + key, palette[key]);
  };

  Object.assign(C, {
    extras: [
      {
        name: "Toggle Dark Mode",
        description: "Applies an inverted page filter",
        run: function () {
          const existing = document.querySelector("#eesa-nightify");
          if (existing) { existing.remove(); return; }
          const style = document.createElement("style");
          style.id = "eesa-nightify";
          style.appendChild(document.createTextNode(
            "html{-webkit-filter:invert(100%) hue-rotate(180deg) contrast(70%) !important;background:#222}" +
            "html img{-webkit-filter:invert(100%) hue-rotate(0deg) contrast(100%) !important}"
          ));
          document.head.appendChild(style);
        },
      },
      {
        name: "Toggle Invert Colors",
        description: "Flips the page colours",
        run: function () {
          const root = document.documentElement;
          root.style.filter = root.style.filter === "invert()" ? "" : "invert()";
          document.querySelectorAll("a, img, video").forEach((node) => {
            if (node.nodeName === "A" && !node.style.background && !node.style.backgroundImage) return;
            node.style.filter = node.style.filter === "invert()" ? "" : "invert()";
          });
        },
      },
      {
        name: "Tab Cloaker",
        description: "Changes the tab icon and title",
        inputs: [
          { name: "Icon URL", type: "text" },
          { name: "Tab Title", type: "text" },
        ],
        run: function (icon, title) {
          let link = document.querySelector("link[rel*='icon']");
          if (!link) {
            link = document.createElement("link");
            link.type = "image/x-icon";
            link.rel = "shortcut icon";
            document.head.appendChild(link);
          }
          link.href = icon || "https://www.blooket.com/favicon.ico";
          document.title = title || "Blooket";
        },
      },
      {
        name: "History Flooder",
        description: "Pushes entries into browser history",
        inputs: [{ name: "Amount", type: "number", min: 1, value: 10 }],
        run: function (count) {
          const here = window.location.href;
          for (let i = 1; i <= count; i++) {
            history.pushState(0, 0, i === count ? here : String(i));
          }
          alertViaFrame("alert", "History flood successful! " + here + " now appears " + count + " times.");
        },
      },
      {
        name: "Auto Clicker",
        description: "Clicks where the cursor sits. S toggles.",
        inputs: [{ name: "Click Delay (ms)", type: "number", min: 1, value: 100 }],
        run: function (delay) {
          const ms = Number.parseInt(delay, 10);
          if (!Number.isSafeInteger(ms) || ms < 1) {
            return alertViaFrame("alert", "Input was not a valid integer");
          }
          if (window.__eesaClicker) window.__eesaClicker.stop();
          let x = 0, y = 0, timer = null, on = true;
          const tick = () => document.elementFromPoint(x, y)?.click?.();
          const start = () => { timer = setInterval(tick, ms); };
          const stop = () => { clearInterval(timer); timer = null; };
          const move = (ev) => { x = ev.clientX; y = ev.clientY; };
          const key = (ev) => {
            if (ev.key !== "s") return;
            if (on) stop(); else start();
            on = !on;
          };
          document.addEventListener("mousemove", move, { passive: true });
          window.addEventListener("keydown", key);
          start();
          window.__eesaClicker = {
            stop() {
              stop();
              document.removeEventListener("mousemove", move);
              window.removeEventListener("keydown", key);
            },
          };
        },
      },
      {
        name: "3D Page",
        description: "Tilts the whole page in 3D. Click again to flatten.",
        type: "toggle",
        enabled: false,
        run: function () {
          const root = document.documentElement;
          const body = document.body;
          if (this.enabled) {
            this.enabled = false;
            root.style.perspective = "";
            root.style.perspectiveOrigin = "";
            body.style.transform = "";
            body.style.transformOrigin = "";
            body.style.transition = "";
            return;
          }
          this.enabled = true;
          root.style.perspective = "1200px";
          root.style.perspectiveOrigin = "50% 50%";
          body.style.transformOrigin = "center center";
          body.style.transition = "transform .4s ease";
          body.style.transform = "rotateY(35deg) rotateX(8deg)";
        },
      },
      {
        name: "Google Snake",
        description: "Classic snake. Arrows or WASD, Space pauses, R restarts. Desktop only.",
        type: "toggle",
        enabled: false,
        run: function () {
          const self = this;

          if (window.__eesaSnake) {
            window.__eesaSnake.destroy();
            window.__eesaSnake = null;
            return;
          }

          if (window.matchMedia && window.matchMedia("(pointer: coarse)").matches) {
            self.enabled = false;
            return alertViaFrame("alert", "Google Snake needs a keyboard. Desktop only.");
          }

          const CELL = 20, COLS = 20, SIZE = CELL * COLS;
          const BEST_KEY = "eesaSnakeBest";

          const host = document.createElement("div");
          host.style.cssText =
            "position:fixed;inset:0;z-index:100000;display:flex;align-items:center;" +
            "justify-content:center;background:rgba(0,0,0,.55);font-family:Nunito,system-ui,sans-serif";

          const card = document.createElement("div");
          card.style.cssText =
            "background:#f6f6f6;border-radius:16px;padding:14px;box-shadow:0 20px 60px rgba(0,0,0,.5)";

          const bar = document.createElement("div");
          bar.style.cssText =
            "display:flex;align-items:center;gap:14px;margin:0 2px 10px;font-weight:800;" +
            "color:#222;font-size:15px";

          const scoreEl = document.createElement("div");
          scoreEl.textContent = "Score 0";

          const bestEl = document.createElement("div");
          bestEl.style.cssText = "margin-left:auto;color:#555";
          bestEl.textContent = "Best " + (parseInt(localStorage.getItem(BEST_KEY) || "0", 10) || 0);

          const closeEl = document.createElement("button");
          closeEl.type = "button";
          closeEl.textContent = "\u00d7";
          closeEl.style.cssText =
            "border:0;background:#e7471d;color:#fff;font-size:20px;line-height:1;" +
            "width:30px;height:30px;border-radius:9px;cursor:pointer;font-weight:700";

          bar.append(scoreEl, bestEl, closeEl);

          const canvas = document.createElement("canvas");
          canvas.width = SIZE;
          canvas.height = SIZE;
          canvas.style.cssText = "display:block;border-radius:12px;background:#aad751";

          card.append(bar, canvas);
          host.append(card);
          document.body.appendChild(host);

          const ctx = canvas.getContext ? canvas.getContext("2d") : null;
          if (!ctx) {
            host.remove();
            self.enabled = false;
            return alertViaFrame("alert", "Canvas is unavailable on this page.");
          }

          const dir = { x: 1, y: 0 };
          const queue = [];
          let snake = [{ x: 9, y: 10 }, { x: 8, y: 10 }, { x: 7, y: 10 }];
          let apple = { x: 14, y: 10 };
          let score = 0;
          let stepMs = 140;
          let acc = 0;
          let last = 0;
          let paused = false;
          let dead = false;
          let raf = 0;

          const freeCell = () => {
            const taken = new Set(snake.map((s) => s.x + "," + s.y));
            const open = [];
            for (let y = 0; y < COLS; y++) {
              for (let x = 0; x < COLS; x++) {
                if (!taken.has(x + "," + y)) open.push({ x, y });
              }
            }
            return open.length ? open[Math.floor(Math.random() * open.length)] : { x: 0, y: 0 };
          };

          const reset = () => {
            snake = [{ x: 9, y: 10 }, { x: 8, y: 10 }, { x: 7, y: 10 }];
            dir.x = 1;
            dir.y = 0;
            queue.length = 0;
            score = 0;
            stepMs = 140;
            acc = 0;
            dead = false;
            paused = false;
            apple = freeCell();
            scoreEl.textContent = "Score 0";
          };

          const turn = (x, y) => {
            const lastDir = queue.length ? queue[queue.length - 1] : dir;
            if (lastDir.x === -x && lastDir.y === -y) return;
            if (lastDir.x === x && lastDir.y === y) return;
            if (queue.length < 2) queue.push({ x, y });
          };

          const step = () => {
            if (queue.length) {
              const next = queue.shift();
              dir.x = next.x;
              dir.y = next.y;
            }
            const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };
            if (
              head.x < 0 || head.y < 0 || head.x >= COLS || head.y >= COLS ||
              snake.some((s) => s.x === head.x && s.y === head.y)
            ) {
              dead = true;
              const best = Math.max(
                score,
                parseInt(localStorage.getItem(BEST_KEY) || "0", 10) || 0
              );
              localStorage.setItem(BEST_KEY, String(best));
              bestEl.textContent = "Best " + best;
              return;
            }
            snake.unshift(head);
            if (head.x === apple.x && head.y === apple.y) {
              score++;
              scoreEl.textContent = "Score " + score;
              stepMs = Math.max(60, stepMs - 6);
              apple = freeCell();
            } else {
              snake.pop();
            }
          };

          const roundRect = (x, y, w, h, r) => {
            ctx.beginPath();
            ctx.moveTo(x + r, y);
            ctx.arcTo(x + w, y, x + w, y + h, r);
            ctx.arcTo(x + w, y + h, x, y + h, r);
            ctx.arcTo(x, y + h, x, y, r);
            ctx.arcTo(x, y, x + w, y, r);
            ctx.closePath();
          };

          const draw = () => {
            for (let y = 0; y < COLS; y++) {
              for (let x = 0; x < COLS; x++) {
                ctx.fillStyle = (x + y) % 2 ? "#a2d149" : "#aad751";
                ctx.fillRect(x * CELL, y * CELL, CELL, CELL);
              }
            }

            ctx.fillStyle = "#e7471d";
            roundRect(apple.x * CELL + 3, apple.y * CELL + 3, CELL - 6, CELL - 6, 5);
            ctx.fill();

            snake.forEach((seg, i) => {
              ctx.fillStyle = i === 0 ? "#2f4bd8" : "#4674e9";
              roundRect(seg.x * CELL + 1, seg.y * CELL + 1, CELL - 2, CELL - 2, i === 0 ? 6 : 4);
              ctx.fill();
            });

            const head = snake[0];
            if (head) {
              ctx.fillStyle = "#fff";
              const ex = head.x * CELL;
              const ey = head.y * CELL;
              if (dir.x !== 0) {
                ctx.fillRect(ex + (dir.x > 0 ? 12 : 5), ey + 5, 3, 3);
                ctx.fillRect(ex + (dir.x > 0 ? 12 : 5), ey + 12, 3, 3);
              } else {
                ctx.fillRect(ex + 5, ey + (dir.y > 0 ? 12 : 5), 3, 3);
                ctx.fillRect(ex + 12, ey + (dir.y > 0 ? 12 : 5), 3, 3);
              }
            }

            if (dead || paused) {
              ctx.fillStyle = "rgba(0,0,0,.55)";
              ctx.fillRect(0, 0, SIZE, SIZE);
              ctx.fillStyle = "#fff";
              ctx.textAlign = "center";
              ctx.font = "700 26px Nunito, system-ui, sans-serif";
              ctx.fillText(dead ? "Game Over" : "Paused", SIZE / 2, SIZE / 2 - 6);
              ctx.font = "600 14px Nunito, system-ui, sans-serif";
              ctx.fillText(
                dead ? "press R to restart" : "press space to resume",
                SIZE / 2,
                SIZE / 2 + 22
              );
            }
          };

          const loop = (now) => {
            raf = requestAnimationFrame(loop);
            if (!last) last = now;
            const dt = Math.min(200, now - last);
            last = now;
            if (!dead && !paused) {
              acc += dt;
              while (acc >= stepMs) {
                acc -= stepMs;
                step();
                if (dead) break;
              }
            }
            draw();
          };

          const onKey = (e) => {
            const k = String(e.key || "").toLowerCase();
            if (!["arrowup", "arrowdown", "arrowleft", "arrowright", "w", "a", "s", "d", " ", "r"].includes(k)) {
              return;
            }
            e.preventDefault();
            e.stopPropagation();
            if (k === "r") { reset(); return; }
            if (k === " ") { if (!dead) paused = !paused; return; }
            if (dead) return;
            if (k === "arrowup" || k === "w") turn(0, -1);
            else if (k === "arrowdown" || k === "s") turn(0, 1);
            else if (k === "arrowleft" || k === "a") turn(-1, 0);
            else if (k === "arrowright" || k === "d") turn(1, 0);
          };

          window.addEventListener("keydown", onKey, true);

          const destroy = () => {
            cancelAnimationFrame(raf);
            window.removeEventListener("keydown", onKey, true);
            host.remove();
            self.enabled = false;
            if (self.element) self.element.style.background = "var(--disabledButton)";
          };

          closeEl.onclick = () => {
            window.__eesaSnake = null;
            destroy();
          };

          apple = freeCell();
          raf = requestAnimationFrame(loop);
          window.__eesaSnake = { destroy };
        },
      },
    ],

    settings: [
      {
        name: "Scale",
        description: "Scales the GUI from 25% to 100%",
        inputs: [{
          name: "Percent scale", type: "number", min: 25, max: 100,
          value: Math.round(100 * (store.data.scale || 1)),
        }],
        run: function (pct) {
          const clamped = Math.min(Math.max(pct, 25), 100);
          store.setItem("scale", clamped / 100);
          gui.style.transform = "scale(" + clamped / 100 + ")";
        },
      },
      {
        name: "Hide Keybind",
        description: "Rebinds the hide shortcut",
        inputs: [{
          name: "Input", type: "function",
          function: (cb) => captureKeys((k) =>
            cb([k.ctrl && "Ctrl", k.shift && "Shift", k.alt && "Alt", k.key && k.key.toUpperCase()]
              .filter(Boolean).join(" + "))),
        }],
        run: function (combo) {
          store.setItem("hide", combo);
          controls.update(store.data.hide || HIDE_DEF, store.data.close || CLOSE_DEF);
        },
      },
      {
        name: "Close Keybind",
        description: "Rebinds the quick-disable shortcut",
        inputs: [{
          name: "Input", type: "function",
          function: (cb) => captureKeys((k) =>
            cb([k.ctrl && "Ctrl", k.shift && "Shift", k.alt && "Alt", k.key && k.key.toUpperCase()]
              .filter(Boolean).join(" + "))),
        }],
        run: function (combo) {
          store.setItem("close", combo);
          controls.update(store.data.hide || HIDE_DEF, store.data.close || CLOSE_DEF);
        },
      },
      ...[
        ["Background Color", "backgroundColor", "--backgroundColor"],
        ["Category List Color", "cheatList", "--cheatList"],
        ["Info Color", "infoColor", "--infoColor"],
        ["Button Color", "defaultButton", "--defaultButton"],
        ["Enabled Toggle Color", "enabledButton", "--enabledButton"],
        ["Disabled Toggle Color", "disabledButton", "--disabledButton"],
        ["Text Color", "textColor", "--textColor"],
        ["Input Color", "inputColor", "--inputColor"],
        ["Content Color", "contentBackground", "--contentBackground"],
      ].map(([name, key, cssVar]) => ({
        name,
        description: "Changes " + name.toLowerCase(),
        inputs: [{ name: "Color", type: "text" }],
        run: function (value) {
          store.setItem("theme." + key, value);
          const sheet = cssVars.sheet;
          if (sheet && sheet.cssRules[0]) {
            sheet.cssRules[0].style.setProperty(cssVar, value);
          }
        },
      })),
      {
        name: "Theme",
        description: "Pick a colour scheme. Applies the moment you choose one.",
        inputs: [{
          name: "Preset", type: "options", live: true,
          selected: () => store.data.themeName || "Default",
          options: Object.keys(THEME_PRESETS),
        }],
        run: function (preset) {
          const palette = THEME_PRESETS[preset];
          if (!palette) return;
          applyTheme(palette, preset);
        },
      },
      {
        name: "Random Theme",
        description: "Rolls one of the built-in colour schemes",
        run: function () {
          const names = Object.keys(THEME_PRESETS);
          const pick = names[Math.floor(Math.random() * names.length)];
          applyTheme(THEME_PRESETS[pick], pick);
        },
      },
      {
        name: "Reset Theme",
        description: "Back to the stock palette",
        run: function () {
          applyTheme(THEME_PRESETS.Default, "Default");
        },
      },
      {
        name: "Export Settings",
        description: "Copies the theme JSON to the clipboard",
        run: async function () {
          await navigator.clipboard.writeText(JSON.stringify(store.data.theme || {}, null, 4));
          alertViaFrame("prompt", "Text copied to clipboard. (Paste below to test)");
        },
      },
      {
        name: "Import Settings",
        description: "Loads a theme from JSON",
        inputs: [{ name: "JSON Data", type: "string" }],
        run: function (raw) {
          let parsed;
          try { parsed = JSON.parse(raw); } catch (_) {
            return alertViaFrame("alert", "Invalid JSON provided");
          }
          const merged = {
            backgroundColor: "rgb(11, 194, 207)", infoColor: "#9a49aa", cheatList: "#9a49aa",
            defaultButton: "#9a49aa", disabledButton: "#A02626", enabledButton: "#47A547",
            textColor: "white", inputColor: "#7a039d", contentBackground: "rgb(64, 17, 95)",
            ...parsed,
          };
          applyTheme(merged);
          store.deleteItem("themeName");
        },
      },
    ],

    chat: [
      {
        element: (() => {
          let seq = 0;
          const body = document.createElement("div");
          body.style.flex = "1";
          body.style.overflow = "auto";
          body.style.padding = "10px";
          body.style.boxSizing = "border-box";
          body.style.display = "flex";
          body.style.flexDirection = "column";

          const header = document.createElement("div");
          header.textContent = "Chat";
          header.style.padding = "5px 10px";
          header.style.borderBottom = "1px solid #ccc";
          header.style.display = "flex";
          header.style.justifyContent = "space-between";
          header.style.fontSize = "14px";

          const themeSelect = document.createElement("select");
          themeSelect.innerHTML = '<option value="light">Light</option><option value="dark">Dark</option>';

          const input = document.createElement("input");
          input.type = "text";
          input.placeholder = "Type a message...";
          input.style.border = "1px solid #ccc";
          input.style.padding = "10px";
          input.style.boxSizing = "border-box";
          input.style.width = "100%";

          const inner = document.createElement("div");
          inner.style.width = "100%";
          inner.style.height = "100%";
          inner.style.display = "flex";
          inner.style.flexDirection = "column";
          inner.style.position = "relative";
          header.appendChild(themeSelect);
          inner.append(header, body, input);

          const applyTheme = (dark) => {
            body.style.background = dark ? "#333" : "#fff";
            body.style.color = dark ? "#fff" : "#000";
            header.style.background = dark ? "#444" : "#f1f1f1";
            header.style.color = dark ? "#fff" : "#000";
            input.style.background = dark ? "#444" : "#fff";
            input.style.color = dark ? "#fff" : "#000";
            themeSelect.style.background = dark ? "#444" : "#f1f1f1";
            themeSelect.style.color = dark ? "#fff" : "#000";
          };
          const savedTheme = localStorage.getItem("eesaChatTheme") || "light";
          applyTheme(savedTheme === "dark");
          themeSelect.value = savedTheme;
          themeSelect.onchange = () => {
            applyTheme(themeSelect.value === "dark");
            localStorage.setItem("eesaChatTheme", themeSelect.value);
          };

          const say = (text) => {
            const line = document.createElement("div");
            line.textContent = text;
            line.style.marginBottom = "5px";
            body.appendChild(line);
            body.scrollTop = body.scrollHeight;
          };

          const handle = (path, val) => {
            if (!val || !String(path).includes("/msg") || !val.msg) return;
            say(String(path).split("/")[2] + ": " + val.msg);
          };

          const send = (text) => {
            const sn = stateNode();
            if (!sn || !sn.props.client.hostId) return say("You must be in a game to chat!");
            const controller = sn.props.liveGameController;
            if (text.charAt(0) === "/") {
              const parts = text.split(" ");
              const cmd = parts.shift().replace("/", "");
              switch (cmd) {
                case "clear": body.innerHTML = ""; break;
                case "code": say("Game Code: " + sn.props.client.hostId); break;
                case "list":
                  controller.getDatabaseVal("c").then((d) =>
                    say("Current Players(" + Object.keys(d || {}).length + "): " + Object.keys(d || {}).join(",")));
                  break;
                case "dump":
                  controller.getDatabaseVal("c/" + parts.join(" ")).then((d) =>
                    say(d ? "Dump: " + JSON.stringify(d) : "Player not found!"));
                  break;
                case "cb":
                  controller.setVal({
                    id: sn.props.client.hostId,
                    path: "c/" + sn.props.client.name,
                    val: { b: parts.join(" ") },
                  });
                  sn.props.client.blook = parts.join(" ");
                  say("Setting blook to " + parts.join(" ") + "!");
                  break;
                case "help":
                  say("Commands: help, clear, code, list, dump <player>, cb <blook>");
                  break;
                default:
                  say("Unrecognized chat command!");
              }
              return;
            }
            controller.setVal({
              id: sn.props.client.hostId,
              path: "c/" + sn.props.client.name + "/msg",
              val: { i: seq++, msg: text },
            });
          };

          input.addEventListener("keydown", (ev) => {
            if (ev.key !== "Enter") return;
            send(ev.target.value);
            ev.target.value = "";
          });
          header.addEventListener("click", (ev) => {
            if (ev.target === themeSelect) return;
            body.classList.toggle("open");
          });

          setTimeout(() => {
            try {
              const sn = stateNode();
              const repo = sn?.props?.liveGameController?._liveApp?.database()
                ?._delegate?._repoInternal?.server_;
              if (!repo) return say("Make sure you're in a game!");
              const original = repo.onDataUpdate_;
              repo.onDataUpdate_ = function (path, val, a, b) {
                handle(path, val);
                return original.call(this, path, val, a, b);
              };
              say("Lobbychat successfully loaded!");
            } catch (err) {
              say("Chat hook failed: " + err.message);
            }
          }, 500);

          const wrapper = document.createElement("div");
          wrapper.className = "alertContainer";
          wrapper.style.cssText =
            "margin:15px;background-color:rgb(0 0 0 / 50%);width:95%;height:370px;" +
            "border-radius:7px;display:flex;flex-direction:column;overflow:hidden;box-sizing:border-box";
          wrapper.appendChild(inner);
          return wrapper;
        })(),
      },
    ],

    alerts: alerts,
  });

  /* ---------------------------------------------------------------------
     12. category rail
     --------------------------------------------------------------------- */
  const CATEGORIES = [
    ["Alerts", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434255/alerts_dsucpi.png", "alerts", true],
    ["Global", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434297/global_cq8tkv.webp", "global", false],
    ["Host", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435147/image-removebg-preview_wljrdo.png", "host", true],
    ["Pirate's Voyage", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435445/download_ruzs9t.svg", "voyage", false],
    ["Gold Quest", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434943/gold_srug2d.svg", "gold", false],
    ["Cafe", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435594/images-removebg-preview_cd6kgf.png", "cafe", false],
    ["Crypto Hack", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434915/crypto_jpiwqh.svg", "crypto", false],
    ["Deceptive Dinos", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435770/Dog_pubpgf.svg", "dinos", false],
    ["Tower Defense", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435770/Laser_Lvl1_lfvg67.svg", "defense", false],
    ["Tower Defense 2", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435769/missile_nqvxdw.svg", "defense2", false],
    ["Factory", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434307/factory_izgbu7.png", "factory", false],
    ["Fishing Frenzy", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434794/fishing_frenzy_gqhmdp.svg", "fishing", false],
    ["Flappy Blook", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743437721/chick_d7scks.svg", "flappy", false],
    ["Tower of Doom", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435342/cards-05_jj0btj.svg", "doom", false],
    ["Crazy Kingdom", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435770/Jester_lvl1_uzhicy.svg", "kingdom", false],
    ["Racing", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743435260/racing_ihojlx.svg", "racing", false],
    ["Battle Royale", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743438026/VS_Lightning_Bolt_Bottom_1_fiyexy.svg", "royale", false],
    ["Blook Rush", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743438076/download_iu7fm7.png", "rush", false],
    ["Monster Brawl", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743438121/Blue_xp_2_m3wqpw.svg", "brawl", false],
    ["Santa's Workshop", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434611/santa_iv1laq.webp", "workshop", false],
    ["Chat", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434319/chat_zt0hkp.webp", "chat", true],
    ["Extras", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434333/extras_jvb85e.png", "extras", true],
    ["Settings", "https://res.cloudinary.com/dhiws7ac5/image/upload/v1743434573/settings_qwvo0c.png", "settings", true],
  ];

  let lastMode = ["Global", C.global, false];

  const openCategory = (label, key, custom) => {
    const cheats = C[key] || [];
    lastMode = [label, cheats, custom];
    renderPanel(label, cheats, custom);
  };

  for (const [label, icon, key, custom] of CATEGORIES) {
    const row = el("div", {
      className: "cheatButton",
      innerHTML: '<img style="height:30px;margin-right:5px" src="' + icon + '">' + label,
    });
    row.onclick = () => openCategory(label, key, custom);
    cheatList.appendChild(row);
    if (key === "global") setTimeout(() => openCategory(label, key, custom), 0);
  }

  /* ---------------------------------------------------------------------
     13. leaderboard feed
     --------------------------------------------------------------------- */
  const modeOf = () => {
    const sn = stateNode();
    const declared = sn?.props?.client?.type;
    if (declared) return String(declared).toLowerCase();
    const p = window.location.pathname;
    if (p.startsWith("/play/racing")) return "racing";
    if (p.startsWith("/play/pirate")) return "voyage";
    if (p.startsWith("/play/factory")) return "factory";
    if (p.startsWith("/play/classic")) return "classic";
    if (p.startsWith("/play/battle-royale")) return "royale";
    if (p.startsWith("/play/toy")) return "toy";
    if (p.startsWith("/play/gold")) return "gold";
    if (p.startsWith("/play/brawl")) return "brawl";
    if (p.startsWith("/play/hack")) return "hack";
    if (p.startsWith("/play/fishing")) return "fishing";
    if (p.startsWith("/play/rush")) return "rush";
    if (p.startsWith("/play/dino")) return "dino";
    if (p.startsWith("/play/defense2")) return "defense2";
    if (p.startsWith("/tower/")) return "doom";
    if (p.startsWith("/cafe")) return "cafe";
    if (p.startsWith("/kingdom")) return "kingdom";
    if (p === "/defense") return "defense";
    return "";
  };

  const scoreKey = {
    voyage: "d", racing: "pr", classic: "p", royale: "e", toy: "t",
    brawl: "xp", defense: "d", defense2: "d", gold: "g", hack: "cr",
    fishing: "w", dino: "f", cafe: "ca", factory: "ca",
  };

  const diffObjects = (a, b) => {
    const out = {};
    for (const k in a) {
      if (!(k in b)) continue;
      if (typeof a[k] === "object" && typeof b[k] === "object") {
        const nested = diffObjects(a[k], b[k]);
        if (nested && Object.keys(nested).length) out[k] = nested;
      } else if (JSON.stringify(a[k]) !== JSON.stringify(b[k])) {
        out[k] = b[k];
      }
    }
    for (const k in b) if (!(k in a)) out[k] = b[k];
    return Object.keys(out).length ? out : null;
  };

  const connectFeed = async () => {
    const sn = stateNode();
    if (!sn) return false;
    const ref = await sn.props.liveGameController.getDatabaseRef("");
    if (!ref) return false;
    alerts[0].connection = ref;
    const store0 = alerts[0];
    ref.on("value", (snap) => {
      const clients = snap.val()?.c || {};
      const delta = diffObjects(store0.data, clients);
      if (!delta) return;
      store0.data = clients;
      const mode = modeOf();
      const key = scoreKey[mode];
      if (!key) return;

      for (const name in delta) {
        const tat = delta[name]?.tat;
        if (typeof tat === "string") {
          const [who, what] = tat.split(":");
          if (mode === "gold" && what === "swap") alerts[0].addAlert(name, "just swapped with " + who);
          else if (mode === "hack" && what) alerts[0].addAlert(name, "just took " + numberFmt(parseInt(what)) + " crypto from " + who);
          else if (mode === "fishing" && delta[name].f === "Frenzy") alerts[0].addAlert(name, "just started a frenzy");
          else if (mode === "fishing" && delta[name].s) alerts[0].addAlert(name, "just sent a " + delta[name].f + " distraction");
          else if (mode === "dino" && what) alerts[0].addAlert(name, String(what) === "true" ? "just caught " + who + " cheating" : "investigated " + who);
          else if (mode === "factory" && delta[name].g) alerts[0].addAlert(name, "activated a glitch");
          else if (mode === "cafe" && delta[name].up) alerts[0].addAlert(name, "upgraded " + who);
        }
      }

      const rows = Object.entries(clients).map(([name, d]) => ({
        name,
        value: d[key] || 0,
      }));
      board.update(rows.sort((a, b) => b.value - a.value));
    });
    return true;
  };

  const feedTimer = setInterval(() => {
    if (alerts[0].connection) { clearInterval(feedTimer); return; }
    connectFeed().catch(() => {});
  }, 5000);

  /* ---------------------------------------------------------------------
     14. gui chrome wiring
     --------------------------------------------------------------------- */
  makeDraggable(controls, gui);
  makeDraggable(dragBtn, gui);

  const minimised = { on: false, saved: new Map() };
  minBtn.onclick = () => {
    if (!minimised.on) {
      for (const child of Array.from(shell.children)) {
        if (child === controlButtons) continue;
        minimised.saved.set(child, child.style.display);
        child.style.display = "none";
      }
      shell.style.height = "55px";
      shell.style.width = "165px";
      gui.style.pointerEvents = "none";
      minimised.on = true;
    } else {
      for (const [child, prev] of minimised.saved) child.style.display = prev || "";
      minimised.saved.clear();
      shell.style.height = "100%";
      shell.style.width = "100%";
      gui.style.pointerEvents = "unset";
      minimised.on = false;
    }
  };

  /* ---------------------------------------------------------------------
     15. teardown
        renderPanel flips `enabled` before run() and every toggle's disable
        branch reads it, so teardown must call run() with the flag still
        true and only clear it afterwards. the old pass set it false first,
        which re-enabled every cheat and leaked its interval.
     --------------------------------------------------------------------- */
  const shutdown = () => {
    gui.remove();
    clearInterval(feedTimer);
    if (alerts[0].connection) {
      try { alerts[0].connection.off(); } catch (_) {}
      alerts[0].connection = null;
    }
    for (const group of Object.values(C)) {
      if (!Array.isArray(group)) continue;
      for (const cheat of group) {
        if (cheat.type !== "toggle" || !cheat.enabled) continue;
        try {
          cheat.run.call(cheat);
        } catch (err) {
          console.error("[" + BRAND + "] teardown failed for " + cheat.name, err);
        }
        cheat.enabled = false;
        if (cheat.element) cheat.element.style.background = "var(--disabledButton)";
      }
    }
    if (window.__eesaClicker) { window.__eesaClicker.stop(); window.__eesaClicker = null; }
    window.removeEventListener("keydown", hotkeys);
  };
  closeBtn.onclick = shutdown;

  const matches = (bind, ev) =>
    !!bind &&
    (bind.ctrl ? ev.ctrlKey : !ev.ctrlKey) &&
    (bind.shift ? ev.shiftKey : !ev.shiftKey) &&
    (bind.alt ? ev.altKey : !ev.altKey) &&
    String(ev.key || "").toLowerCase() === String(bind.key || "").toLowerCase();

  const hotkeys = (ev) => {
    const hide = store.data.hide || HIDE_DEF;
    const close = store.data.close || CLOSE_DEF;
    if (matches(hide, ev)) {
      ev.preventDefault();
      gui.style.display = gui.style.display === "block" ? "none" : "block";
      return;
    }
    if (matches(close, ev)) {
      ev.preventDefault();
      shutdown();
    }
  };
  window.addEventListener("keydown", hotkeys);

  console.log(
    "%c " + BRAND + "'s Blooket GUI %c v2.2 ",
    "background:#0bc2cf;color:#000;font-size:1.4rem;border-radius:4px 0 0 4px;padding:2px 8px",
    "background:#8000ff;color:#fff;font-size:1.4rem;border-radius:0 4px 4px 0;padding:2px 8px"
  );
  console.log("Hide: Ctrl+E | Quick disable: Ctrl+X");
})();
