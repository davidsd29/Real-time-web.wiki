# Real Time Socket Events

The application makes extensive use of socket events, but what exactly are they?

## What are sockets ?

Socket.IO is a library that enables low-latency, bidirectional and event-based communication between a client and a server.
It is built on top of the WebSocket protocol and provides additional guarantees like fallback to HTTP long-polling or automatic reconnection.

Sockets are used oom real time events going on. Here you can think of whats app. If one egrbuiker sends a message, the other must receive it immediately. This is done on the server and then sent to the client side using sockets and displayed to the other user.

## Join Room Event

This event is directly executed by the host. This is done when the host has validly completed and submitted the form. This event is directly executed by the host. This is done when the host has validly completed and submitted the form. But it is also executed by the guest player. Only at a later stage

### Cleint side

```js
start.form.addEventListener('submit', (event) => {
	// Whenever the server emits 'user joined', log it in the chat body
	if (start.name.value) {
		let number = event.target
			.querySelector('button')
			.getAttribute('data-room');
		const player = {
			name: start.name.value,
			team: start.team.value,
			room: number,
		};

		socket.emit('joinRoom', player, 'host');
	}
});
```

### Server Side

As parameters, I take the player and the type of player. Because this function is used by the host and guest, I give an extra string to distinguish between them. When the function is executed by the host, I first check if the roomnumber the host has doesn't already exist. If it does exist, a new one is generated and this is done as many times until it comes up with a roomnumber that does not yet exist.

The reason I do this is because the roomnumber is randomly generated and there is a chance that it has already generated a certain number before, to prevent that, I do a small check.

```js
socket.on('joinRoom', (player, type) => {
	const rooms = getRoomNumbers();
	if (type === 'host') {
		if (rooms.includes(player.room)) {
			console.log('room already exists, new room number generated');
			player.room = (Math.floor(Math.random() * 10000) + 10000)
				.toString()
				.substring(1);
		}
	}

	const user = userJoin(socket.id, player.name, player.room, player.team);
	socket.join(user.room);

	//when player connects, send the team to the client
	socket.emit('playerTeam', user.team);

	// Welcome current user
	socket.emit(
		'message',
		formatMessage(botName, 'Welcome to Scribble Tittle Tattle!')
	);

	// broadcast globally (all clients) that a person has connected to a specific room
	socket
		.to(user.room)
		.emit(
			'message',
			formatMessage(botName, `${user.username} has joined the chat`)
		);
});
```

## Check Room Event

### Cleint Side

```js
guest.form.addEventListener('submit', (event) => {
	event.preventDefault();
	// Whenever the server emits 'user joined', log it in the chat body
	if (guest.name.value && guest.room.value) {
		const player = {
			name: guest.name.value,
			room: guest.room.value,
		};

		socket.emit('checkRoom', player, 'guest');
	}
});

socket.on('roomExists', (exist, player) => {
	if (exist) {
		socket.emit('joinRoom', player, 'guest');
		guest.form.submit();
	} else {
		popUp.notValid.classList.remove('hidden');
		setTimeout(() => {
			popUp.notValid.classList.add('hidden');
		}, 4000);
	}
});
```

### Server Side

The checkroom event accompanies the 'Room Exist' and 'Join Room' events. Since there may be multiple rooms, it is first checked if that room does exist. If it exists, the 'roomExists' event is fired but also if it does not exist. However, it is given another value; A boolean that is true or false.
With this boolean, I can give feedback back to the user in the client side. Of course, if the room does not exist then the user should find out. If it does exist then the 'JoinRoom' event is fired and the guest joins the given room.

```js
socket.on('checkRoom', (player) => {
	const rooms = getRoomNumbers();

	if (rooms.includes(player.room)) {
		socket.emit('roomExists', true, player);
	} else {
		console.log('room does not exist');
		socket.emit('roomExists', false, player);
	}
});
```

## Start Game Event

Once everyone isjoined, the host presses start Game and the game can begin. This is handled by the startGame event.

The event selevates a random being, assigns a randomm player who gets the controls and starts the timer. But this is only executed if more than 2 players are present.

### Client side

```js
.on('startGame', () => {
		currentSeconds = time;
		startBtn.classList.add('hidden');

		socket.on('changeTimer', (time) => {
			currentSeconds = time;
			timer.textContent = time;
		});
	})
```

### Sever side

```js
socket.on('startGame', (room) => {
	newRound(socket, room);
});
```

## Message Events

For the message events I use 2 types of events:

1. The chatMessage event. This is only used by the players. It is fired when the user sends a message and it takes a number of parrameters into the object.
   The user, the message itself, the room in which the message is sent and the team colour of the user who sent the message.

2 The message event. This event is used by the players and by the chat bot. Therefore check in the client side if the username contains the word bot because then another function is fired. Through this event, messages are shared and created to all clients in the room

### Client side

```js
chat.form.addEventListener('submit', (event) => {
	event.preventDefault();
	let user_name = event.target
		.querySelector('button')
		.getAttribute('data-host');

	host = user_name;

	if (chat.input.value) {
		const chat_bolb = {
			user: user_name,
			text: chat.input.value,
			room: event.target
				.querySelector('button')
				.getAttribute('data-room-number'),
			team: event.target.querySelector('button').getAttribute('data-team'),
		};

		// Tell the server your username and message
		socket.emit('chatMessage', chat_bolb);
		chat.input.value = '';
		chat.input.focus();
	}
});

sockets.on('message', (message, roomNumber, team) => {
	let botMessage = message.username.includes('Bot');
	if (botMessage) {
		log(message.text);
		return;
	} else {
		addMessageElement(message, roomNumber, team, socket);
	}

	chat.messages.scrollTop = chat.messages.scrollHeight;
});
```

### Sever side

```js
socket.on('chatMessage', (message) => {
	io.in(message.room).emit(
		'message',
		formatMessage(message.user, message.text),
		message.room,
		message.team
	);
});

// Welcome current user
socket.emit(
	'message',
	formatMessage(botName, 'Welcome to Scribble Tittle Tattle!')
);

socket
	.to(user.room)
	.emit(
		'message',
		formatMessage(botName, `${user.username} has joined the chat`)
	);
```

## Draw Event

In the game, the user can draw in the canvas. This drawing must also be shown to the other players at the same time. This is what the draw events are responsible for. To make this possible, 4 socket events are used:

1 startDrawing: This sends the mouse positions from where the user starts drawing.

2 move: This sends the mouse positions while holding the mouse in the canvas.

3 stopDrawing: This sends the mouse position if the user no longer has the mouse key down or if the mouse falls outside the canvas's frame.

4 Drawing: This sends the drawn coordinates from the client to the server and back to the other clients.

### Client side

```js
// if user starts drawing
socket.on('startDrawing', (coordinates) => {
	isDrawing = true;
	mouseVector = { x: coordinates[0], y: coordinates[1] };
});

// if user is drawing
socket.on('move', (coordinates) => {
	if (!isDrawing) return;
	drawLine(coordinates, currntColor, lineWidth);
});

// if user stops drawing
socket.on('stopDrawing', (coordinates) => {
	if (!isDrawing) return;
	isDrawing = false;
	mouseVector = { x: coordinates[0], y: coordinates[1] };
	drawLine(coordinates, currntColor, lineWidth);
});

function drawLine(coordinates, currentColor, brushSize) {
	if (isDrawing) {
		canvasContex.beginPath();
		canvasContex.strokeStyle = currentColor;
		canvasContex.lineWidth = brushSize;

		canvasContex.moveTo(mouseVector.x, mouseVector.y);
		canvasContex.lineTo(coordinates[0], coordinates[1]);
		canvasContex.stroke();

		mouseVector = { x: coordinates[0], y: coordinates[1] };

		socket.emit('drawing', {
			x: coordinates[0],
			y: coordinates[1],
			color: currentColor,
			brushSize: brushSize,
		});

		socket.on('drawing', drawEvent);
	}
}
```

### Sever side

```js
socket.on('drawing', (drawLine) => {
	io.emit('draw', drawLine);
});

socket.on('startDrawing', (coordinations) => {
	io.emit('startDrawing', coordinations);
});

socket.on('stopDrawing', (coordinations) => {
	io.emit('stopDrawing', coordinations);
});

socket.on('move', (coordinations) => {
	io.emit('move', coordinations);
});
```

## Check Answer Event

VERZINNEN

### Client side

```js
const checkAwnser = (message, roomNumber, team, socket) => {
	if (message.text.toLowerCase() == drawWord.textContent.toLowerCase()) {
		// celebrate the winner
		console.log(`winner is ${message.username} from team ${team}`);
		popUp.correct.querySelector('span:first-of-type').textContent =
			message.username;
		popUp.correct.querySelector('span:last-of-type').textContent = team;
		popUp.correct.classList.add('open');

		setTimeout(() => {
			popUp.correct.classList.remove('open');
		}, 4000);

		if (team === 'red') {
			socket.emit(
				'correctAnswer',
				roomNumber,
				'red',
				(points.redPoints += 1)
			);
		} else {
			socket.emit(
				'correctAnswer',
				roomNumber,
				'blue',
				(points.bluePoints += 1)
			);
		}
	}
};

socket.on('sendPoints', (room, team, points) => {
	if (team === 'red') {
		points.teamRed.textContent = points;
	} else {
		points.teamBlue.textContent = points;
	}

	socket.emit('newRound', room);
});
```

### Sever side

```js
socket.on('correctAnswer', (room, team, points) => {
	socket.broadcast.emit('sendPoints', team, points);
	// io.to(room).emit('sendPoints',room, team, points);
});
```

## Timer Event

VERZINNEN

### Client side

```js
settings.form.addEventListener('submit', (event) => {
	event.preventDefault();

	const timerSeconnds = event.target.querySelector('input[type=number]').value;
	socket.emit('changeTimer', timerSeconnds);
});

soket.on('startTimer', (room, settingSecondes, start) => {
	chat.leave.classList.remove('hidden');
	if (start) {
		if (settingSecondes !== 0) time = settingSecondes;

		let id = setInterval(() => {
			//Update view every 1s
			time -= 1;
			updateTimer(time, id, room, socket);
		}, 1000);
	}
});
```

### Sever side

```js
socket.on('startTimer', (room, started) => {
	io.in(room).emit('startTimer', started);
});

socket.on('changeTimer', (time) => {
	settingsSeconds = time;
});
```
