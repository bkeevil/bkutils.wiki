## General Useage:
Each class type or object should instantiate its own copy of _TLogDispatcher_ with a unique name. Log messages are sent using a _TLogDispatcher_.

An application can instantiate one or more copies of _TLogListener_ (or it's descendant classes). TLogListener descendant are provided to log messages to a file(_TLogFileListener_), console (_TLogCRTListener_) or a string list (_TLogStringsListener_). You can also implement your own logging listener classes.

There can be multiple log listeners, each having different filter conditions.

## Classes:

Class | Description
--- | ---  
_TLogDispatcher_ | Sends messages to the logging system
_TLogListener_ | Receives messages from all of the log dispatchers and provides filtering capabilities
_TLogFileListener_ | Logs messages to a text file
_TLogCRTListener_ | Logs messages to the terminal using the writeln() method of the CRT unit
_TLogStringsListener_ | Logs messages to a TStrings object or its descendants

## Log Message Types

By default the listeners and dispatchers allow all message types to pass the filter. (i.e. The DEFAULT_LOG_MESSAGE_TYPES is misnamed. It used to be the default but this was changed to ALL_LOG_MESSAGE_TYPES.)
 
```pascal
type TLogMessageType  = (mtInfo, mtWarning, mtDebug, mtError);
type TLogMessageTypes = set of TLogMessageType;
const ALL_LOG_MESSAGE_TYPES = [mtInfo, mtWarning, mtDebug, mtError];
const DEFAULT_LOG_MESSAGE_TYPES = [mtInfo, mtWarning, mtError];
const MESSAGE_TYPE_STRINGS: array[TLogMessageType] of String = ('INFO','WARNING','DEBUG','ERROR');
```

## Events

`TLogMessageEvent = procedure (Dispatcher: TLogDispatcher; MessageType: TLogMessageType; Message: String) of object;`

## Functions

_LogMessageString() constructs a text string used by _TLogFileListener_ and _TLogCRTListener_. Format string is `Format('%-18s [%-8s] (%-12s) %s',[DateTimeToStr(Now),T,D,M]);`

`function LogMessageString(Dispatcher: TLogDispatcher; MessageType: TLogMessageType; Message: String): String;`

## TLogListener

```pascal
TLogListener = class(TObject)`
  procedure Message(Dispatcher: TLogDispatcher; MessageType: TLogMessageType; Message: String); virtual;
  property Enabled: Boolean read FEnabled write FEnabled;
  property TypeFilter: TLogMessageTypes read FTypeFilter write FTypeFilter;
  property NameFilter: String read FNameFilter write FNameFilter;
  property OnMessage: TLogMessageEvent read FOnMessage write FOnMessage;
```

## TLogFileListener

```pascal
TLogFileListener = class(TLogListener)
  constructor Create(Filename: String; Append: Boolean = True);
```

## TLogCRTListener

Logs to the terminal. Uses colored syntax highlighting.

`TLogCRTListener = class(TLogListener)`

MessageType | Text Color
--- | ---
mtInfo | LightCyan
mtDebug | LightGray
mtWarning | Yellow
mtError | Red 

## TLogStringsListener

You need to provide a TStrings descendant in the constructor. This is useful for logging to a TMemo.Lines property.

```pascal
TLogStringsListener = class(TLogListener)
  constructor Create(Strings: TStrings);
  property Strings: TStrings read FStrings;
```

## TLogDispatcher 

The _Name_ property identifies the class or object sending the log message. Its is up to the programmer to decide on meaningful names. This value is passed through to the _TLogListener_ objects.

The _Filter_ property is a set of log message types that this dispatcher will send. It is useful for turning off _mtDebug_ messages for specific classes or objects.

The _Enabled_ property can be set to false to turn off logging for specific classes or objects.

```pascal
TLogDispatcher = class(TObject)
  constructor Create(AName: String);
  procedure Send(MessageType: TLogMessageType; Message: String); overload;
  procedure Send(MessageType: TLogMessageType; Message: String; Args: array of const); overload;
  property Enabled: Boolean read FEnabled write FEnabled;
  property Name: String read FName write FName;
  property Filter: TLogMessageTypes read FFilter write FFilter;
```

## TLogObject

A TObject class that provides a _Log_ property, which is a _TLogDispatcher_ instance. Provided as a convenience. The default _Name_ used for log messages sent is the _TObject.ClassName_ of the object being created.

```pascal
TLogObject = class(TObject)
  property Log: TLogDispatcher read FLog;
```