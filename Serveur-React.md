Ici la documentation de l'utilisation et du développement sur le serveur react.

## Abonnement à un évenement :

Pour s'abonner à un evenement de la connexion socket vous devrez suivre le code ci-après

```import SubscribeToEvent from "../../components/SubscribeToEvent";

function SubscriptionFoo() {
  const [fooEvents, setFooEvents] = useState([]);

  // This is a trick to keep the same function reference
  const onFooEventRef = useRef((event) => {
    setFooEvents((fooEvents) => [...fooEvents, event]);
  });

  useEffect(() => {
    // Subscribe to the event
    const unsub = SubscribeToEvent("foo", onFooEventRef.current);

    return () => {
      // Clean up the subscription to avoid memory leaks
      unsub();
    };
  }, []);

  return (
    <></>
  )
}```