# Library Class
```ts
/** Library `event-source-hook` static class that provides `EventSource` hooking utilities. */
export default class ESHook {
  /* ------------------------------- Properties ------------------------------- */

  /** Hook function invoked when a new `EventSource` is instanced. */
  static get createHook(): HookCreateFunction | null;
  /** Hook function invoked when a new `EventSource` is instanced. */
  static set createHook(func: HookCreateFunction | null);

  /** Hook function invoked just before an event is received on any connection. */
  static get eventHook(): HookEventFunction | null;
  /** Hook function invoked just before an event is received on any connection. */
  static set eventHook(func: HookEventFunction | null);

  /** Is the provided event hook function async? */
  static get isEventHookAsync(): boolean;

  /** Is the native `EventSource` spoofed by the library? */
  static get enabled(): boolean;

  /* --------------------------------- Methods -------------------------------- */

  /**
   * Swap the native `EventSource` constructor with a spoofed one.
   * Any opened connections will be spoofed by the library while enabled.
   */
  static enable(): void;

  /**
   * Swap the native `EventSource` constructor back in.
   * Any opened connections while disabled will not be spoofed by the library even after re-enabling.
   * @note Hook event function will still be called while disabled.
   */
  static disable(): void;
  
  /**
   * Simulate a received event. It will be handled as if it was an authentic event received from the server.
   * @note The `simulated` property is set to `true` on the `MessageEvent` object.
   * @param eventSource - Connection where the event should be received.
   * @param type - Event type. Use `message` if you want a non-typed event (default type).
   * @param options - Options to be passed to the event (such as data).
   */
  static simulate(eventSource: EventSource | HookedEventSource, type: string, options?: MessageEventInit): void;
}
```

# Interfaces
```ts
export interface HookedEventSource extends EventSource {...}

/* ------------------------------ Message Event ----------------------------- */

export interface ExtendedMessageEvent extends MessageEvent {
  /** Tell that this event is simulated. */
  simulated?: boolean;
}

export interface MutableMessageEvent extends ExtendedMessageEvent {...}

/* --------------------------- Event Hook Function -------------------------- */

export interface HookEventFunctionSync {
  /**
   * Hook function used to modify or block the event just before being received.
   * @param type - Received event type.
   * @param event - Received event object (which is mutable). You might be interested to modify `event.data`.
   * @param eventSource - Connection that received the event.
   * @returns A `MessageEvent` object, or `null` to block.
   */
  (type: string, event: MutableMessageEvent, eventSource: HookedEventSource): MutableMessageEvent | null;
}

export interface HookEventFunctionAsync {
  /**
   * Async hook function used to modify or block the event just before being received.
   * @param type - Received event type.
   * @param event - Received event object (which is mutable). You might be interested to modify `event.data`.
   * @param eventSource - Connection that received the event.
   * @param result - Function to be called to return asynchronously a `MessageEvent` object, or `null` to block
   */
  (type: string, event: MutableMessageEvent, eventSource: HookedEventSource, result: (event: MutableMessageEvent | null) => void): void;
}

export type HookEventFunction = HookEventFunctionSync | HookEventFunctionAsync;

/* -------------------------- Create Hook Function -------------------------- */

export interface HookCreateFunction {
  /**
   * Hook function used to intercept new instanced `EventSource`.
   * @param eventSource New connection.
   */
  (eventSource: HookedEventSource): void;
}
```